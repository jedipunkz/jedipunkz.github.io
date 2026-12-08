---
title: "llm-d の推論ルーティングを Kubernetes, GPU なしに docker compose で検証した"
description: "分散推論の router である llm-d v1.1.0 を、file-discovery plugin で Kubernetes なしの docker compose 上に構築し、GPU 不要の inference simulator を相手に prefix-cache-aware routing、負荷回避、session affinity、endpoint の増減、tenant ごとの priority 制御、agentgateway との連携を確認しました"
date: 2026-12-08T12:00:00+09:00
tags: ["llm-d", "vLLM", "Envoy", "agentgateway", "Docker"]
categories: ["AI", "SRE"]
draft: false
---
こんにちは。[ジェダイパンくず🍞](https://x.com/jedipunkz) です。

前回の記事 [agentgateway](/post/agent-gateway/) では、エージェントから LLM への通信を gateway に通しました。LLM を自前の推論サーバを複数台並べて提供する場合は、gateway の先に、リクエストごとに送り先の推論サーバへリクエストを 振り分けるレイヤが必要です。このレイヤを担う OSS が [llm-d](https://github.com/llm-d/llm-d) です。llm-d は 2026 年 10 月に 1.0 が、12 月 7 日に v1.1.0 がリリースされました。

llm-d は Kubernetes 上で動かす前提のプロジェクトに見えます。しかし 2026 年 5 月の公式ブログ [No Kubernetes? No Problem: llm-d Now Runs Anywhere](https://llm-d.ai/blog/running-llm-d-without-kubernetes) で、Kubernetes なしで動かす方法が紹介されました。このブログは、推論サーバの一覧をファイルから読む file-discovery plugin の設計と、Slurm や Ray の環境で使う動機を説明しています。

この記事では、ブログに加えて次のことを行いました。

- llm-d の router を docker compose で動かし、推論サーバには GPU 不要の simulator を使った
- prefix-cache-aware routing、負荷回避、session affinity、endpoint の増減を、振り分け先と latency の数値で確かめた
- `--objectives-file` を使い、Kubernetes の外でも tenant ごとの priority 制御が効くことを確かめた
- agentgateway を手前に置き、API key から tenant と priority を決めるようにした

コードは前回のリポジトリの `llm-d/` ディレクトリに置いてあります。

https://github.com/jedipunkz/agent-gateway-playground/tree/main/llm-d

検証したバージョンは llm-d-router v1.1.0、llm-d-inference-sim v1.1.0、Envoy v1.33.2、agentgateway v1.7.0 です。環境は WSL2 上の Linux で、Docker 29.1.3 と Docker Compose 2.40.3 を使いました。

## llm-d の仕組み

llm-d の router の構成は次の図のとおりです。

```mermaid
flowchart LR
  K[("InferencePool<br/>Kubernetes")] -.->|"(1)"| EPP
  F[("endpoints.yaml<br/>file-discovery")] -.->|"(1)"| EPP
  subgraph EPP["EPP"]
    direction TB
    FL[filter] --> SC[scorer] --> PK[picker]
  end
  EPP -.->|"(2) /metrics"| M1
  C[client] -->|"(3)"| PX["proxy<br/>Envoy"]
  PX -->|"(4) ext_proc"| EPP
  EPP -->|"(5) 送り先"| PX
  PX -->|"(6)"| M1["推論サーバ<br/>vLLM など"]
  PX --> M2["推論サーバ"]
  PX --> M3["推論サーバ"]
```

llm-d の router は、Kubernetes の [Gateway API Inference Extension](https://gateway-api-inference-extension.sigs.k8s.io/) の仕組みの上に作られています。router は次の 2 つのプロセスで構成されます。

- proxy: client からリクエストを受け、推論サーバに転送する。今回は Envoy を使う
- EPP (Endpoint Picker): リクエストの中身と各推論サーバの状態を見て、送り先を 1 台選ぶ

図の番号ごとの処理は次のとおりです。

1. EPP が推論サーバの一覧を得ます。Kubernetes 上では InferencePool という custom resource と Pod の情報から得ます。file-discovery plugin を使うと、YAML ファイルから読みます。Kubernetes なしで動かすときに変わるのはこの部分だけで、2 以降は Kubernetes 上と同じです。
2. EPP が各推論サーバの `/metrics` を定期的に取得し、待ち行列の長さや KV cache の使用率を把握します。
3. client が proxy にリクエストを送ります。
4. proxy がリクエストを EPP に渡します。proxy と EPP は、Envoy の [External Processing (ext_proc)](https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/ext_proc_filter) という gRPC の仕組みでつながります。
5. EPP が plugin を filter、scorer、picker の順に実行して送り先を 1 台選びます。filter は候補の推論サーバを絞り、scorer は残った候補に点数を付け、picker は点数を見て 1 台選びます。EPP は選んだ推論サーバのアドレスを `x-gateway-destination-endpoint` header に入れて proxy に返します。
6. proxy の `ORIGINAL_DST` cluster が、header のアドレスへリクエストを転送します。proxy の設定には推論サーバの一覧を書きません。

公式リポジトリには Kubernetes なしで動かす手順 [guides/no-kubernetes-deployment](https://github.com/llm-d/llm-d/tree/main/guides/no-kubernetes-deployment) があります。この手順は `docker run` のコマンドを順に実行する形で、推論サーバには GPU 上の vLLM を使っています。今回はこの手順の設定ファイルを元に、docker compose の構成を作りました。

## 構成図

```mermaid
flowchart LR
  C[client] -->|:8081| E[Envoy]
  A[agentgateway<br/>シナリオ 07] -->|:8081| E
  E <-->|ext_proc gRPC :9002| P[EPP<br/>file-discovery]
  P -.->|"endpoints.yaml"| F[("epp/")]
  P -.->|"/metrics"| S0
  E -->|x-gateway-destination-endpoint| S0[sim-0]
  E --> S1[sim-1]
  E --> S2[sim-2]
```

推論サーバには [llm-d-inference-sim](https://github.com/llm-d/llm-d-inference-sim) を 3 台並べました。llm-d-inference-sim は vLLM と同じ形式の API と Prometheus metrics を返す simulator で、GPU なしで動きます。応答開始までの時間は `--time-to-first-token`、1 token あたりの生成時間は `--inter-token-latency`、同時に処理するリクエスト数の上限は `--max-num-seqs` で指定します。

各シナリオは `run.sh` で実行します。スクリプトが compose を起動し、終了時に止めます。

```sh
cd llm-d
./scenarios/01-basic/run.sh
```

### compose の構成

file-discovery plugin の endpoint 一覧には、IPv4 アドレスしか書けません。ホスト名は名前解決されません。そこで compose の network の subnet を固定し、各 container に IP アドレスを割り当てました。

```yaml
services:
  sim-0:
    image: ghcr.io/llm-d/llm-d-inference-sim:v1.1.0
    command:
      - --model=${MODEL:-Qwen/Qwen3-0.6B}
      - --max-num-seqs=${SIM_MAX_NUM_SEQS:-5}
      - --time-to-first-token=${SIM0_TTFT:-${SIM_TTFT:-200ms}}
      - --inter-token-latency=${SIM_ITL:-20ms}
      # ...
    networks:
      llmd:
        ipv4_address: 172.30.89.10
  # sim-1 は 172.30.89.11、sim-2 は 172.30.89.12

networks:
  llmd:
    ipam:
      config:
        - subnet: 172.30.89.0/24
```

EPP が読む `endpoints.yaml` には、この IP アドレスを書きます。

```yaml
endpoints:
  - name: sim-0
    address: 172.30.89.10
    port: "8000"
  - name: sim-1
    address: 172.30.89.11
    port: "8000"
  - name: sim-2
    address: 172.30.89.12
    port: "8000"
```

EPP の起動引数です。`--pool-name` と `--pool-namespace` は本来 InferencePool を指定する引数で、file-discovery ではラベルとしてだけ使われます。

```yaml
  epp:
    image: ghcr.io/llm-d/llm-d-router-endpoint-picker:v1.1.0
    command:
      - --config-file=/etc/epp/${EPP_CONFIG:-config.yaml}
      - --pool-name=file-discovery
      - --pool-namespace=default
      - --objectives-file=/etc/epp/objectives.yaml
      - --grpc-port=9002
      - --metrics-port=9090
      - --secure-serving=false
      - --metrics-endpoint-auth=false
      - --health-checking=true
      - --allow-experimental-plugins=${EPP_ALLOW_EXPERIMENTAL:-false}
    volumes:
      - ${EPP_DIR:-./epp}:/etc/epp:ro
    ports:
      - 127.0.0.1:9090:9090
```

公式の手順から変えたのは `--metrics-endpoint-auth=false` です。EPP の metrics endpoint は既定で認証が有効で、認証には Kubernetes の TokenReview API を使います。Kubernetes の外では TokenReview API が無いので認証を無効にし、host 側へは `127.0.0.1` にだけ公開しました。

EPP の設定ファイルは公式の手順と同じです。以降、この設定を「公式の設定」と呼びます。

```yaml
apiVersion: llm-d.ai/v1
kind: EndpointPickerConfig

plugins:
  - name: file-discovery
    type: file-discovery
    parameters:
      path: /etc/epp/endpoints.yaml
      watchFile: true

  - type: approx-prefix-cache-producer
  - type: inflight-load-producer
  - type: prefix-cache-affinity-filter
  - type: token-load-scorer

  - name: metrics-source
    type: metrics-data-source
  - name: metrics-extractor
    type: core-metrics-extractor

schedulingProfiles:
  - name: default
    plugins:
      - pluginRef: prefix-cache-affinity-filter
      - pluginRef: token-load-scorer

dataLayer:
  injectDefaults: false
  discovery:
    endpoints:
      pluginRef: file-discovery
  sources:
    - pluginRef: metrics-source
      extractors:
        - pluginRef: metrics-extractor
```

Kubernetes 上の設定との違いは、`dataLayer.discovery.endpoints.pluginRef` に file-discovery を指定している部分だけです。`metrics-source` は各推論サーバの `/metrics` を定期的に取得し、待ち行列の長さや KV cache の使用率を EPP に渡します。

Envoy の設定も公式の手順を元にしました。転送先を確認するために、access log に `%UPSTREAM_HOST%` を出しています。Envoy の access log は既定で 10 秒ごとにしか書き出されないので、`--file-flush-interval-msec 200` を付けて起動しました。

```yaml
clusters:
  - name: original_destination_cluster
    type: ORIGINAL_DST
    lb_policy: CLUSTER_PROVIDED
    original_dst_lb_config:
      use_http_header: true
      http_header_name: x-gateway-destination-endpoint
```

## シナリオ 01: EPP を通して推論サーバに届ける

Envoy の `:8081` に、OpenAI 互換の chat completion のリクエストを 6 件送りました。1 件の応答が返ってから次の 1 件を送ります。user のメッセージは `question 1: 3f9a0c...` のように、番号と 16 文字のランダムな 16 進数を並べた文字列です。EPP には、prompt の先頭が過去のリクエストと一致すると、そのリクエストを送ったのと同じ推論サーバに送る仕組みがあります。この仕組みはシナリオ 02 で確かめます。6 件の prompt で共通するのは先頭の `question ` だけなので、このシナリオでは prompt の一致によって送り先が偏ることはありません。`x-req-id` header は、access log とリクエストを突き合わせるために付けた ID です。1 件目のリクエストは次の形で、16 進数の部分は実行のたびに変わります。

```sh
curl -s http://127.0.0.1:8081/v1/chat/completions \
  -H 'Content-Type: application/json' -H 'x-req-id: q1' \
  -d '{"model":"Qwen/Qwen3-0.6B","max_tokens":20,
       "messages":[{"role":"user","content":"question 1: 3f9a0c1b7d2e4a68"}]}'
```

転送先は Envoy の access log で確認しました。列は左から、リクエストの ID、HTTP status、転送先、処理時間の ms です。以降のシナリオも、特に書かない限りこれと同じ形のリクエストを Envoy に送ります。

```plain
## EPP が endpoints.yaml から読んだ endpoint
sim-0
sim-1
sim-2

## Envoy の access log (id status upstream duration_ms)。upstream が EPP の選んだ宛先
q1 200 sim-0 226
q2 200 sim-1 244
q3 200 sim-2 305
q4 200 sim-0 387
q5 200 sim-1 263
q6 200 sim-2 223
```

EPP は `endpoints.yaml` から 3 台を読み込みました。Envoy は EPP が選んだ推論サーバに転送し、6 件は 3 台に順番に振り分けられました。

## シナリオ 02: prefix-cache-aware routing

推論サーバは、処理した prompt の計算結果を KV cache としてメモリに残します。次の prompt の先頭が前の prompt と同じなら、その部分を計算し直さずに済みます。KV cache は推論サーバごとに持つので、効くのは同じ推論サーバに送ったときだけです。

EPP は、どの推論サーバにどの prompt を送ったかを覚えています。新しい prompt の先頭が、ある推論サーバに送った過去の prompt と 80% 以上一致すれば、EPP は送り先をその推論サーバに絞ります。公式の設定のうち、この処理に関わる部分は次のとおりです。

```yaml
plugins:
  - type: approx-prefix-cache-producer   # 過去に送った prompt との一致率を推定する
  - type: prefix-cache-affinity-filter   # 一致率 80% 以上の推論サーバに候補を絞る
  - type: token-load-scorer              # 残った候補に、処理中の token が少ないほど高い点数を付ける
schedulingProfiles:
  - name: default
    plugins:
      - pluginRef: prefix-cache-affinity-filter
      - pluginRef: token-load-scorer
```

比較に使う `random-picker` の設定は、prompt も負荷も見ずに送り先をランダムに選びます。次の部分以外は公式の設定と同じです。

```yaml
plugins:
  - type: random-picker
schedulingProfiles:
  - name: default
    plugins:
      - pluginRef: random-picker
```

同じ system prompt や同じ資料を毎回付けて質問する使い方を想定し、先頭に約 3,400 文字の英文を置いた prompt を作りました。先頭の英文は 4 種類で、文書 A〜D と呼びます。文書 A のリクエストの user のメッセージは次の形です。最後の 16 進数は毎回ランダムに変えます。

```plain
Document A, section 01: the checkout service writes orders to the primary database. Document A, section 02: the checkout service writes orders to the primary database. ... (section 40 まで続く)
Question 1 about document A: 8c2f0e1a9b3d
```

文書ごとに後ろの質問だけを変えた 4 件を、A の 4 件、B の 4 件、C の 4 件、D の 4 件の順に 1 件ずつ送りました。公式の設定と `random-picker` の設定で同じリクエストを送り、文書ごとに各推論サーバへ何件送られたかを数えました。

```plain
## 公式の設定
文書 A: sim-0 に 4 件
文書 B: sim-1 に 4 件
文書 C: sim-2 に 4 件
文書 D: sim-0 に 4 件

## random-picker
文書 A: sim-0 に 1 件、sim-1 に 2 件、sim-2 に 1 件
文書 B: sim-0 に 1 件、sim-1 に 1 件、sim-2 に 2 件
文書 C: sim-0 に 1 件、sim-1 に 2 件、sim-2 に 1 件
文書 D: sim-0 に 1 件、sim-2 に 3 件
```

公式の設定では、同じ文書の 4 件はすべて同じ推論サーバに送られました。2 件目以降は prompt の先頭が 1 件目と一致するので、EPP は 1 件目を処理した推論サーバに KV cache が残っていると判断し、同じ推論サーバに送りました。`random-picker` は prompt の一致を見ないので、同じ文書でも 2〜3 台にばらけました。

## シナリオ 03: 遅い推論サーバを避ける

sim-0 だけ応答開始までの時間を 3 秒にし、sim-1 と sim-2 は 200ms のままにしました。

```yaml
services:
  sim-0:
    command:
      - --time-to-first-token=${SIM0_TTFT:-${SIM_TTFT:-200ms}}
      # ...
  sim-1:
    command:
      - --time-to-first-token=${SIM_TTFT:-200ms}
      # ...
  # sim-2 は sim-1 と同じ
```

compose.yaml では、sim-0 の `--time-to-first-token` だけを環境変数 `SIM0_TTFT` で変えられるようにしています。

```sh
SIM0_TTFT=3s docker compose up -d
```

EPP 側で負荷を見るのは、公式の設定の次の部分です。`inflight-load-producer` が、EPP が各推論サーバに送ってまだ応答が終わっていないリクエストと token を数えます。`token-load-scorer` は、その token が少ない推論サーバほど高い点数を付けます。

```yaml
plugins:
  - type: inflight-load-producer   # 推論サーバごとに処理中のリクエストと token を数える
  - type: token-load-scorer        # 処理中の token が少ないほど高い点数を付ける
schedulingProfiles:
  - name: default
    plugins:
      - pluginRef: prefix-cache-affinity-filter
      - pluginRef: token-load-scorer
```

リクエストはシナリオ 01 と同じ形で、内容は 1 件ずつ違います。5 つの送信処理を並列に動かし、それぞれが応答を待ってから次の 1 件を送る形で 6 件ずつ、合計 30 件を送りました。同時に処理中のリクエストは最大 5 件です。EPP の設定は、公式の設定とシナリオ 02 で示した `random-picker` の設定で比べました。

```plain
## 公式の設定
sim-0    4 件  平均  3094 ms
sim-1   13 件  平均   276 ms
sim-2   13 件  平均   267 ms
client から見た latency: 平均 0.65s

## random-picker
sim-0   11 件  平均  3102 ms
sim-1    9 件  平均   250 ms
sim-2   10 件  平均   302 ms
client から見た latency: 平均 1.31s
```

公式の設定では、sim-0 に送られたのは 30 件中 4 件でした。sim-0 は応答が遅く、処理中の token が溜まるので `token-load-scorer` の点数が下がり、選ばれにくくなりました。`random-picker` は負荷を見ないので、sim-0 にも 3 分の 1 程度の 11 件が送られ、client から見た平均 latency は 0.65 秒から 1.31 秒に延びました。

## シナリオ 04: session affinity

複数往復の会話を同じ推論サーバに送り続けると、前の turn までの KV cache を使えます。`session-affinity-filter` を有効にすると、EPP は選んだ推論サーバを `x-session-token` という response header で client に返します。client が次のリクエストでこの header を送り返すと、EPP は同じ推論サーバに送ります。

```yaml
plugins:
  - type: session-affinity-filter
    parameters:
      strategy: encoded_endpoint_header
      encodedEndpointHeaderConfig:
        header: x-session-token
```

毎回内容の違う 6 件を、token を送り返す場合と送り返さない場合で送りました。

```plain
token を送り返さない: sim-0 sim-1 sim-2 sim-0 sim-1 sim-2
token を送り返す    : sim-0 sim-0 sim-0 sim-0 sim-0 sim-0
```

token を送り返すと、6 件とも sim-0 に送られました。token の値は `default/sim-0` を base64 にしただけで、署名はありません。そのため client が値を書き換えれば、任意の推論サーバを指定できます。

## シナリオ 05: endpoint の増減と推論サーバの停止

EPP がファイルの変更を検知するのは、公式の設定の file-discovery plugin に `watchFile: true` を付けているためです。

```yaml
plugins:
  - name: file-discovery
    type: file-discovery
    parameters:
      path: /etc/epp/endpoints.yaml
      watchFile: true   # ファイルの変更を検知して読み直す
```

`endpoints.yaml` から sim-2 を外し、その後で戻しました。公式の手順にならい、新しい内容を別名のファイルに書いてから `mv` で置き換えています。sim-2 を外すときは、次の内容に置き換えました。

```sh
cat > endpoints.yaml.tmp <<'YAML'
endpoints:
  - {name: sim-0, address: 172.30.89.10, port: "8000"}
  - {name: sim-1, address: 172.30.89.11, port: "8000"}
YAML
mv endpoints.yaml.tmp endpoints.yaml
```

それぞれの状態で、シナリオ 01 と同じ形のリクエストを 6 件、1 件ずつ送りました。EPP は再起動せずにファイルを読み直し、ログに `endpoints file changed, reloading` を出しました。

```plain
## sim-2 を外した後
sim-0    3 件
sim-1    3 件

## sim-2 を戻した後
sim-0    2 件
sim-1    2 件
sim-2    2 件
```

次に、`endpoints.yaml` には残したまま sim-1 の container を止めました。

```sh
docker compose stop sim-1
```

止めた後の 6 件は sim-0 と sim-2 にだけ送られ、エラーは返りませんでした。EPP は sim-1 の `/metrics` を取得できなくなりました。sim-1 を候補から外したのは `utilization-detector` という plugin です。設定ファイルには書いていませんが、EPP が既定で scheduling profile に追加します。EPP の起動ログに出ていた既定値は次のとおりです。

```plain
queueDepthThreshold: 5               # 待ち行列が 5 件以上なら詰まっているとみなす
kvCacheUtilThreshold: 0.8            # KV cache の使用率が 80% 以上なら詰まっているとみなす
metricsStalenessThreshold: 200ms     # metrics が 200ms 以上更新されなければ古いとみなす
stalenessPolicy: saturated           # metrics が古い推論サーバは詰まっているとみなす
```

metrics を取れなくなった sim-1 は詰まっているとみなされ、候補から外れました。sim-1 を `docker compose start sim-1` で起動し直すと、sim-1 にも振り分けが戻りました。

## シナリオ 06: tenant ごとの priority 制御

1 つの推論基盤を対話用途と batch 用途で共有すると、batch の大量のリクエストが推論サーバの待ち行列を埋め、対話のリクエストが待たされます。llm-d の flow control を有効にすると、EPP は推論サーバが詰まったときにリクエストを自分の queue に溜め、priority の高いものから送ります。

Kubernetes 上では priority を InferenceObjective という custom resource で定義します。Kubernetes の外では、`--objectives-file` で同じ内容をファイルから渡せます。リクエストは `x-llm-d-inference-objective` header で objective を指定します。

```yaml
objectives:
  - name: interactive
    priority: 100
  - name: batch
    priority: 0
```

EPP の設定では、feature gate で flow control を有効にしました。また、推論サーバの待ち行列が 1 件でもあれば詰まっているとみなすように `queueDepthThreshold` を 1 にしました。既定の 5 では、EPP が queue に溜める前に simulator 側の待ち行列にリクエストが入ったためです。

```yaml
featureGates:
  - flowControl
plugins:
  - name: utilization-detector
    type: utilization-detector
    parameters:
      queueDepthThreshold: 1
  # ...
```

objective `batch` のリクエストを 60 件同時に送り、0.5 秒後に objective `interactive` のリクエストを 5 件送りました。3 台の simulator が同時に処理できるのは合わせて 15 件なので、batch の 60 件で詰まった状態になります。

```plain
## flow control なし
batch      : 60 件  平均 1.56s
interactive:  5 件  平均 2.42s

## flow control あり
batch      : 60 件  平均 1.87s
interactive:  5 件  平均 0.79s
```

flow control を有効にすると、interactive の平均 latency は 2.42 秒から 0.79 秒に下がりました。代わりに batch の平均は 1.56 秒から 1.87 秒に延びました。

## シナリオ 07: agentgateway から llm-d に送る

シナリオ 06 では、client が自分で `x-llm-d-inference-objective` header を付けていました。この方法では、batch 用の client でも header に `interactive` と書けば優先されます。priority は client の申告ではなく、client が誰かによって決めるべきです。

そこで、前回の記事で使った agentgateway を llm-d の手前に置きました。agentgateway は client の API key を確かめ、API key ごとに決めた objective と tenant を header に入れて llm-d に転送します。client が同じ名前の header を付けていても、agentgateway が上書きします。

```yaml
llm:
  policies:
    apiKey:
      keys:
      - key: $CHAT_KEY
        metadata:
          team: team-chat
          objective: interactive
      - key: $BATCH_KEY
        metadata:
          team: team-batch
          objective: batch
    transformations:
      request:
        set:
          x-llm-d-inference-fairness-id: apiKey.team
          x-llm-d-inference-objective: apiKey.objective
  # 転送先は llm-d の Envoy (http://127.0.0.1:8081/v1)
```

`apiKey.objective` は、認証に使った API key の `metadata.objective` を指す CEL 式です。

このシナリオで確かめたことは次の 2 つです。

1. batch の API key を使う client が header で `interactive` を名乗っても、batch として扱われるか
2. client が API key だけを送り、llm-d 用の header を付けなくても、シナリオ 06 と同じく interactive が優先されるか

### 1. header で interactive を名乗っても batch として扱われるか

batch の API key に加えて、`x-llm-d-inference-objective: interactive` header を付けたリクエストを 1 件送りました。EPP がどの tenant と priority として受け取ったかは、EPP の metrics で確認しました。

```plain
EPP に届いた値: fairness_id=team-batch priority=0
```

結果、client が付けた `interactive` は、agentgateway が API key の metadata の `batch` で上書きしました。EPP は objective `batch` を、シナリオ 06 の `objectives.yaml` で priority 0 に対応付けています。そのため EPP には priority 0 として届きました。`interactive` として届いていれば priority 100 になります。

### 2. API key だけで interactive が優先されるか

client は `Authorization` header に API key だけを付け、llm-d 用の header は付けずに送りました。シナリオ 06 と同じく、batch の API key で 60 件を同時に送り、0.5 秒後に chat の API key で 5 件送りました。

```plain
batch      : 60 件  平均 2.07s
interactive:  5 件  平均 1.21s
```

interactive の平均 latency は 1.21 秒で、batch の 2.07 秒より短くなりました。シナリオ 06 で flow control を使わなかったときの interactive は平均 2.42 秒だったので、agentgateway が付けた header で priority 制御が効いたことが分かります。

2 つの結果から、agentgateway と llm-d は次のように役割を分けられることが分かりました。agentgateway は API key で client を認証し、その client の tenant と priority を決めます。llm-d は agentgateway が付けた header に従い、送り先の推論サーバと処理の順番を決めます。client は API key だけを持てばよく、priority を偽ることもできません。

## 気になった点

下記は検証中に気になった点です。

- `endpoints.yaml` には IPv4 アドレスしか書けないので、compose で container の IP アドレスを固定する必要がありました。
- EPP の metrics endpoint の認証は Kubernetes の TokenReview API を使うので、Kubernetes の外では無効にするしかありません。別のホストから metrics を取得するなら、network 側で接続元を絞る必要があります。
- file-discovery では data source が 1 つ以上必要です。`random-picker` だけの設定で metrics の取得も外したところ、EPP は `data layer enabled but no data sources configured` で起動時に終了しました。
- `session-affinity-filter` は v1.1.0 では Alpha で、EPP に `--allow-experimental-plugins` を付けないと起動時にエラーで終了します。また `x-session-token` には署名がありません。
- `prefix-cache-affinity-filter` のパラメータ `peakPrefillThroughput` の既定値は、公式の手順によると H100 上の Qwen3-32B で測った値です。実際の GPU で使うなら、自分の環境で測り直す必要があります。
- 推論サーバの起動と停止、`endpoints.yaml` の更新は、Kubernetes なしでは利用者が別の仕組みで行います。止まった推論サーバは候補から外れますが、一覧には残ります。

## まとめ

llm-d の router を、Kubernetes なしの docker compose で動かしました。file-discovery plugin で推論サーバの一覧をファイルから読むと、それ以外の EPP の設定は Kubernetes 上と同じものを使えました。GPU が無くても、llm-d-inference-sim を相手に prefix-cache-aware routing、負荷回避、session affinity、endpoint の増減、priority 制御を確認できました。

agentgateway と組み合わせると、agentgateway が API key で tenant と priority を決め、llm-d がその header を見て送り先と処理順を決めます。client は API key だけを送れば済み、llm-d 用の header を詐称できません。


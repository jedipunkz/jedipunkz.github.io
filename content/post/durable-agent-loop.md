---
title: "Temporal/Restate/DBOS を Go で比較し Durable Execution を理解する"
description: "同じ Go の agent loop を Temporal・Restate・DBOS の 3 つの durable execution エンジンで動かし、worker を kill -9 したときの再開位置、ツールの2重実行、人間の承認待ち状態を確かめました"
date: 2026-12-02T12:00:00+09:00
Categories: ["AI", "Go", "SRE", "Agent"]
draft: false
---

こんにちは。[ジェダイパンくず🍞](https://x.com/jedipunkz) です。

前回の記事 [Google ADK Go 2.x の Dynamic Workflow とその為のガードレール](/post/adk-go-dynamic-loop/) では、Claude Code のような自律的なワークフロー構築とそのループを安全に止める為のガードレール策について扱いました。その中で、ガードレールの状態はプロセスのメモリにあり、別のプロセスで再開するとトークン集計がゼロから始まる、と書きました。

今回の話はそれに対する解決策を模索する内容でループの状態そのものを永続化する話です。

Durable Execution 無しの世界だと課題があると認識していました。下記です。

- 済んだモデル呼び出しをもう一度行うので、トークンをもう一度払う
- モデルの応答は毎回変わるので、やり直した loop が前回と同じ調査をたどるとは限らない
- サービスの再起動のような副作用のある tool を、もう一度実行してしまう
- 人間の承認を待っている間はプロセスを生かしておく必要があり、デプロイや障害でプロセスが落ちると待ちが消える

そこで今回は、同じ Go の agent loop を [Temporal Go SDK](https://docs.temporal.io/develop/go), [Restate Go SDK: Durable steps](https://docs.restate.dev/develop/go/durable-steps),[DBOS Transact Go](https://github.com/dbos-inc/dbos-transact-golang) の 3 つのエンジンで動かすサンプルコードを書いて worker を `kill -9` で落とし、再起動後にどこから再開するか、LLM の呼び出しや副作用が再実行されるかを確かめています。

- [Temporal Go SDK](https://docs.temporal.io/develop/go)
- [Restate Go SDK: Durable steps](https://docs.restate.dev/develop/go/durable-steps)
- [DBOS Transact Go](https://github.com/dbos-inc/dbos-transact-golang)

動作確認のために書いたコードは下記に置いてあります。

https://github.com/jedipunkz/adk-playground/tree/main/durable-agent-loop

検証したバージョンは次のとおりです。環境は WSL2 上の Linux で、各エンジンのサーバは Docker で動かしました。

| 対象 | バージョン |
|---|---|
| Go | 1.27.4 |
| Temporal | Go SDK v1.52.0、dev server は Temporal CLI 1.10.1 |
| Restate | Go SDK v1.2.0、Restate Server 1.7.14 |
| DBOS | DBOS Transact Go v1.10.0、PostgreSQL 17.6。SQLite でも確認 |
| ADK Go | v2.8.0。モデルのインターフェースだけ使用 |


## 3 つのエンジンの方式

動かす前にそれぞれのエンジンの方式をまとめてみました。

3 つとも「workflow の関数を最初から実行し直し、記録済みの step は結果だけを返す」という点は同じです。違うのは、記録をどこに持ち、誰が再実行を始めるかです。

Temporal は、workflow の実行を event history として Temporal Server に記録します。activity は外部とやり取りする step で、その開始と結果も event です。worker が落ちると、Temporal Server が activity のタイムアウトを検知して再試行させます。workflow は別の worker で history から replay されます。

Restate では workflow の呼び出しを invocation と呼びます。Restate Server は invocation ごとに journal を持ちます。worker は普通の HTTP サービスで、Restate Server から呼ばれます。worker が落ちると、Restate Server は再試行として worker をもう一度呼び、journal を渡します。`restate.Run` で囲んだ処理のうち journal に結果があるものは、実行されずに結果だけが返ります。

DBOS はサーバを持たず、ライブラリとしてアプリのプロセスに入ります。step の結果は PostgreSQL に書きます。worker のプロセスは起動時に、自分が担当していて PENDING のまま残っている workflow を探し、最初から実行し直します。

どれも workflow の関数を実行し直すので、workflow のコードは同じ入力に対して同じ順で step を呼ぶ必要があります。時刻・乱数・環境変数を workflow のコードで直接読むと、再実行のときに前回と違う step を呼ぶことがあります。Temporal と Restate は replay のときに記録との食い違いを検出します。DBOS も、記録された step の名前と実行しようとした step の名前が違えば `UnexpectedStep` のエラーにします。

## サンプルの構成

agent loop はエンジンに依存しない 1 つの関数 `agent.Run` として書きました。各エンジンが実装するのは、次の `Runtime` インターフェースの 3 メソッドだけです。

```go
type Runtime interface {
	RunID() string
	CallModel(turn int, history []*genai.Content) (ModelTurn, error)
	CallTool(call ToolCall) (ToolResult, error)
	WaitApproval(req ApprovalRequest) (Approval, error)
}
```

```mermaid
flowchart LR
  L[agent.Run<br/>共通の loop] --> R{Runtime}
  R --> T[Temporal<br/>activity / signal + timer]
  R --> S[Restate<br/>restate.Run / durable promise]
  R --> D[DBOS<br/>RunAsStep / Recv]
  T --> TS[(Temporal Server)]
  S --> RS[(Restate Server)]
  D --> PG[(PostgreSQL)]
```

モデルは ADK Go の `model.LLM` インターフェースで受け取ります。`GOOGLE_API_KEY` があれば Gemini、なければ台本どおりに動くスタブを使います。この記事の結果はすべてスタブで取りました。

スタブは「checkout-api のエラー率が上がった」という障害を調べ、5 回のモデル呼び出しで調査を終えます。この記事では、モデル呼び出しの 1 回を 1 ターンと呼びます。

| ターン | モデルの応答 | 応答を受けて loop が実行するもの |
|---|---|---|
| 1 | メトリクスを見たい | tool `query_metrics` |
| 2 | ログを見たい | tool `query_logs` |
| 3 | 直近のデプロイを見たい | tool `list_deploys` |
| 4 | サービスを再起動したい | 人間の承認を待ってから tool `restart_service` |
| 5 | 原因と対処のまとめ | なし。loop が終わる |

`restart_service` だけが副作用を持つ tool です。loop は実行の前に人間の承認を待ちます。承認されなかった場合やタイムアウトした場合は、その旨を tool の結果としてモデルに返します。

### 3 つのエンジンでの書き方

モデル呼び出しを step にする部分を並べます。どれも「step の中でモデルを呼び、結果をエンジンに記録させる」だけです。

Temporal は activity にします。activity は worker に登録した関数で、workflow からは名前で呼びます。

```go
func (r *runtime) CallModel(turn int, history []*genai.Content) (agent.ModelTurn, error) {
	var mt agent.ModelTurn
	err := workflow.ExecuteActivity(r.ctx, "GenerateTurn", r.runID, turn, history).Get(r.ctx, &mt)
	return mt, err
}
```

Restate は `restate.Run` で。

```go
func (r *runtime) CallModel(turn int, history []*genai.Content) (agent.ModelTurn, error) {
	return restate.Run(r.ctx, func(rc restate.RunContext) (agent.ModelTurn, error) {
		return r.steps.Model(rc, r.runID, turn, history)
	}, restate.WithName(fmt.Sprintf("model-%d", turn)))
}
```

DBOS は `dbos.RunAsStep` で。

```go
func (r *runtime) CallModel(turn int, history []*genai.Content) (agent.ModelTurn, error) {
	return dbos.RunAsStep(r.ctx, func(ctx context.Context) (agent.ModelTurn, error) {
		return r.steps.Model(ctx, r.runID, turn, history)
	}, dbos.WithStepName(fmt.Sprintf("model-%d", turn)), dbos.WithStepMaxRetries(3))
}
```

承認待ちに使う仕組みは、エンジンごとに違います。

| | 承認の受け取り | タイムアウト |
|---|---|---|
| Temporal | signal (`workflow.GetSignalChannel`) | `workflow.NewTimer` と `workflow.NewSelector` で先に来た方を取る |
| Restate | durable promise (`restate.Promise`) を別の handler `Approve` で resolve する | `restate.After` と `restate.WaitFirst` で先に来た方を取る |
| DBOS | `dbos.Recv` で topic `approval` のメッセージを受け取る | `dbos.Recv` の引数 |

Restate の例です。

```go
func (r *runtime) WaitApproval(req agent.ApprovalRequest) (agent.Approval, error) {
	promise := restate.Promise[agent.Approval](r.ctx, promiseName)
	timeout := restate.After(r.ctx, r.approvalTimeout)

	first, err := restate.WaitFirst(r.ctx, promise, timeout)
	if err != nil {
		return agent.Approval{}, err
	}
	if first == timeout {
		return agent.Approval{TimedOut: true}, nil
	}
	return promise.Result()
}
```

タイムアウトの長さは、環境変数ではなく workflow の入力として渡しています。workflow のコードで環境変数を読むと、再実行したプロセスの環境変数が違っていたときに挙動が変わるためです。

### 実際に実行されたものを数える ledger

ledger は、このサンプルで独自に用意した実行記録のファイルです。

モデル呼び出し・tool・サービスの再起動は、実行するたびに 1 行ずつ `state/ledger.jsonl` に追記します。追記するのはエンジンではなく、step の中で動くサンプルのコードです。そのため、エンジンが結果を記録する前に worker が落ちた step も、実行した時点で ledger に残ります。

エンジン自身の記録とは別に ledger を用意したのは、再実行を 3 つのエンジンで同じ形で数えるためです。エンジンが記録するのは主に step の結果で、記録の形式もエンジンごとに違います。結果を記録する前に落ちた実行がどう残るかも、エンジンごとに違います。ledger なら、どのエンジンでも同じ step を何回実行したかが行数で分かります。

シナリオの結果はこの ledger で示すので、読み方を先に書いておきます。ledger の 1 行が 1 回の実行です。

| 行 | 意味 |
|---|---|
| `model turn 2` | 2 ターン目のモデル呼び出し |
| `tool query_logs (call-2)` | tool の実行。`call-2` はモデルが付けた tool call の ID |
| `restart <key>` | `restart_service` によるサービスの再起動 |
| `dedup <key>` | idempotency key が使用済みだったため、再起動を省いた記録 |

各行の `pid` は、その行を実行した worker のプロセス ID です。worker を落として起動し直すと、pid が変わります。同じ step が 2 回実行されると、2 回目の行の末尾に `<- executed 2 times` が付きます。

また落とす瞬間を揃えるために、`CRASH_AT` という環境変数を用意しました。指定した地点で worker が自分に SIGKILL を送ります。

| `CRASH_AT` | 落ちる瞬間 |
|---|---|
| `model-<turn>` | モデルは応答し、トークンも消費したが、結果は未記録 |
| `tool-<name>` | tool は実行したが、結果は未記録 |
| `after-restart` | サービスは再起動したが、結果は未記録 |

CLI は 3 エンジンで揃えています。

```bash
./temporal worker               # worker を起動する。kill するのはこれ
./temporal start -id temporal-1 # run を開始する
./temporal approve -id temporal-1 -by alice
./temporal result -id temporal-1
./ledger -run temporal-1        # 実際に実行されたものを表示する
```

確かめたシナリオは次の 4 つです。

| シナリオ | worker を落とす瞬間 | 確かめること |
|---|---|---|
| 1 | 2 ターン目のモデル応答を受け取った直後 | 済んだモデル呼び出しや tool をもう一度実行するか |
| 2 | サービス再起動の承認を待っている間 | 承認待ちを失わずに、続きから再開できるか |
| 3 | サービスを再起動した直後 | サービスの再起動を 2 回実行してしまうか |
| 4 | 落とさない。承認しないまま放っておく | 承認がタイムアウトしたとき、loop がどう終わるか |

## シナリオ 1: モデルの応答直後に落とす

モデルの応答を受け取った直後に worker が落ちたとき、どこからやり直すかを確かめます。最初からやり直すなら、済んだモデル呼び出しの分もトークンを払い直すことになります。

worker を落とすのは、2 ターン目の応答を受け取った直後です。この時点の loop は次の状態です。

- 1 ターン目のモデル呼び出しと、それを受けた `query_metrics` は終わっていて、エンジンに記録済み
- 2 ターン目のモデル呼び出しは応答を返したが、エンジンはまだその結果を記録していない

手順と、Temporal で取った ledger です。

```bash
CRASH_AT=model-2 ./temporal worker
./temporal start -id temporal-1
# worker が SIGKILL で落ちたら、もう一度起動する
./temporal worker
./ledger -run temporal-1
```

```
run temporal-1
  12:13:09.609 pid=83252   model turn 1
  12:13:12.697 pid=83252   tool query_metrics (call-1)
  12:13:12.784 pid=83252   model turn 2
  12:13:19.806 pid=83295   model turn 2  <- executed 2 times
  12:13:27.902 pid=83295   tool query_logs (call-2)
  12:13:27.995 pid=83295   model turn 3
  12:13:31.084 pid=83295   tool list_deploys (call-3)
  12:13:31.175 pid=83295   model turn 4
```

1 ターン目と `query_metrics` は 1 行ずつで、再実行されていません。2 ターン目のモデル呼び出しだけが 2 行あり、2 行目は pid 83295 の新しい worker が実行しています。新しい worker は、記録済みの 1 ターン目と `query_metrics` の結果をエンジンから受け取り、記録のない 2 ターン目から実行し直しました。そのあとは 3 ターン目、4 ターン目と普通に進んでいます。

モデル呼び出しは 1 回分だけ余計に行われ、その分のトークンを払いました。Restate と DBOS でも、2 回実行されたのは 2 ターン目のモデル呼び出しだけでした。

3 つのエンジンで違ったのは、kill から再開までの時間です。

- Temporal では、kill から約 5 秒後に 2 ターン目が再実行されました。activity に `HeartbeatTimeout: 5 * time.Second` を設定し、activity の実行中は 1 秒ごとに heartbeat を送っています。Temporal Server は、heartbeat が 5 秒届かないことで worker が止まったと判断しました。heartbeat がなければ、今回は 2 分に設定した `StartToCloseTimeout` が切れるまで再試行されません。
- Restate では、worker の起動から数秒後に再開しました。Restate Server は invocation を指数バックオフで再試行しています。新しい worker を呼ぶのは、次の再試行のときです。
- DBOS では、worker を起動した直後に再開しました。worker は起動時に PENDING の workflow を探して再実行するためです。worker を起動しない限り、workflow は再開しません。

## シナリオ 2: 承認待ちの間に落とす

人間の承認を待っている間に worker が落ちたとき、承認待ちを失わずに続きから再開できるかを確かめます。承認には数時間かかることがあり、その間に worker がデプロイや障害で再起動することは普通に起こります。

手順は次のとおりです。

1. run を開始する。loop は 4 ターン目で `restart_service` を提案し、承認待ちになる
2. 承認待ちの間に、worker を `kill -9` で落とす
3. 承認を送る
4. worker を起動し直す

Restate ではこの順で行いました。Temporal と DBOS では 3 と 4 を入れ替え、worker を起動し直してから承認しました。Restate の ledger です。

```
run restate-4
  12:24:06.124 pid=88159   model turn 1
  12:24:06.831 pid=88159   tool query_metrics (call-1)
  12:24:06.837 pid=88159   model turn 2
  12:24:07.543 pid=88159   tool query_logs (call-2)
  12:24:07.549 pid=88159   model turn 3
  12:24:08.258 pid=88159   tool list_deploys (call-3)
  12:24:08.264 pid=88159   model turn 4
  12:24:17.081 pid=88280   restart restate-4/call-4
  12:24:17.088 pid=88280   model turn 5
```

1〜4 ターン目と 3 つの tool は、落とす前の pid 88159 の worker が 1 回ずつ実行しています。起動し直した pid 88280 の worker は、届いていた承認に従って `restart_service` を実行し、5 ターン目で調査を終えました。`<- executed 2 times` の行はありません。承認待ちに入る前の step はすべて記録済みで、承認もエンジンに届いて記録されていたためです。Temporal と DBOS でも、承認待ちに入る前の step が 2 回実行されることはありませんでした。

3 つのエンジンで違ったのは、承認を待っている間に待機状態を持つ場所です。

- Temporal と Restate では、サーバが待機状態を持ちます。Restate では、待っている invocation は suspend され、worker のプロセスは要りません。worker が 1 台も動いていなくても、サーバのタイマーは進みます。
- DBOS は、worker のプロセスが `dbos.Recv` で待ちます。タイムアウトの期限は DB に記録されるので、worker を再起動しても待つのは残りの時間だけです。ただし待っている間は、その workflow を担当する worker が動いている必要があります。DBOS には、待っている workflow を DB に退避する suspend mode もあります。`Config` のコメントによると、suspend mode は Transact Enterprise の機能です。

Restate で、worker が落ちている間に承認を送れるようにするには、承認の送り方を変える必要がありました。これは「気になった点」に書きます。

## シナリオ 3: 副作用の直後に落とす

副作用のある tool を実行した直後に worker が落ちたとき、同じ副作用を 2 回実行してしまうかを確かめます。このサンプルの副作用は、`restart_service` によるサービスの再起動です。

worker を落とすのは、承認を受けて `restart_service` がサービスを再起動した直後です。サービスはもう再起動していますが、エンジンはまだ tool の結果を記録していません。シナリオ 1 のとおり、エンジンは記録のない step を再実行します。そのため、何も対策しなければ再起動がもう一度行われます。

これを防ぐために、`restart_service` には idempotency key を付けました。実際のデプロイ API が idempotency key を受け付けるのを真似たものです。同じ key で 2 回呼ばれたら、再起動せずに 1 回目の結果を返します。key は `<run ID>/<tool call ID>` です。run ID は workflow ID で、tool call ID は記録済みのモデル応答の一部です。どちらも再実行で変わらないので、再実行された step も同じ key を作ります。

```go
func IdempotencyKey(runID string, c ToolCall) string { return runID + "/" + c.ID }
```

key を使った場合の Temporal の ledger の後半です。シナリオ 01 と同じ run の続きです。

```
  12:13:31.175 pid=83295   model turn 4
  12:13:53.028 pid=83295   restart temporal-1/call-4
  12:14:00.050 pid=83791   dedup temporal-1/call-4
  12:14:05.157 pid=83791   model turn 5
model calls: 6, tool executions: 3, restarts: 1, deduplicated restarts: 1, repeated executions: 1, worker processes: 3
```

`restart` の行は 1 つだけです。worker が落ちたあと、pid 83791 の新しい worker が `restart_service` を再実行しました。しかし key が使用済みだったので再起動はせず、`dedup` を記録しました。

次は `IDEMPOTENCY=off` で key を外し、同じことを Restate で行った ledger の後半です。

```
  12:20:31.690 pid=86799   restart restate-2/call-4
  12:22:59.025 pid=87734   restart restate-2/call-4  <- executed 2 times
  12:22:59.031 pid=87734   model turn 5
model calls: 5, tool executions: 3, restarts: 2, deduplicated restarts: 0, repeated executions: 1, worker processes: 3
```

`restart` の行が 2 つあり、サービスは 2 回再起動されました。3 つのエンジンとも結果は同じです。durable execution は step の結果を記録しますが、外部の処理と記録を 1 つのトランザクションにはできません。副作用の二重実行を防ぐのは、呼ばれる側の API が idempotency key を受け付けるかどうかです。

DBOS は step の結果を PostgreSQL に書くので、副作用も同じ PostgreSQL への書き込みであれば、step と同じトランザクションにできる可能性があります。今回のサンプルでは試していません。

## シナリオ 4: 承認がタイムアウトする

承認が来ないまま時間が過ぎたとき、loop がどう終わるかを確かめます。このシナリオでは worker を落としません。

`APPROVAL_TIMEOUT=3s` で run を開始し、承認せずに放っておきました。4 ターン目で `restart_service` が承認待ちになり、3 秒後にタイムアウトします。loop はタイムアウトをエラーにせず、`approval timed out` を `restart_service` の結果としてモデルに返します。5 ターン目のモデルはこれを読み、再起動の代わりに v1.42 の rollback を提案して終わりました。3 つのエンジンとも同じ結果です。DBOS で実行した run の結果です。

```json
{
  "run_id": "dbos-3",
  "turns": 5,
  "stop": "answered",
  "answer": "Cause: v1.42 (10:00) lowered DB_POOL_SIZE from 50 to 20; payments-db refuses connections and checkout-api errors at 18% since 10:07.\nAction: the restart did not run (approval timed out), so roll back v1.42 instead.",
  "tokens": 6000,
  "actions": [
    "restart_service checkout-api: approval timed out"
  ]
}
```

`answer` の `Action` に rollback の提案が、`actions` にタイムアウトしたことが入っています。

タイムアウトをエラーにせず tool の結果として返すのは、前回の記事のガードレールと同じ考え方です。モデルは理由を読んで次の手を選べます。

## 運用面の比較

| | Temporal | Restate | DBOS |
|---|---|---|---|
| 必要なインフラ | Temporal Server と、その裏の DB | Restate Server。単一バイナリ | PostgreSQL。Go 版は SQLite も使える |
| ライセンス | Server・Go SDK とも MIT | Server は BSL 1.1、Go SDK は MIT | Go 版は MIT。suspend mode などは Transact Enterprise |
| OpenTelemetry | Go SDK に `go.temporal.io/sdk/contrib/opentelemetry` がある | Server は `--tracing-endpoint` に OTLP で trace を送る。Go SDK は受けた W3C trace context を引き継ぐ | Go 版 v1.10.0 の go.mod には OpenTelemetry の依存がない |


## 気になった点

### Restate で approve が返ってこなかった

最初は `approve` コマンドを、Restate の ingress に対する `Request` による同期呼び出しで書いていました。worker が落ちている間にこれを実行すると、コマンドが返ってきませんでした。

承認を受け取る `Approve` は、promise を resolve するだけですが、それ自体が workflow の handler です。handler は worker の上で動くので、worker がいなければ実行されず、同期呼び出しは結果を待ち続けます。非同期に送る `Send` に変えると、Restate Server が呼び出しを保持し、worker が戻った時点で実行するようになりました。

```go
res, err := ingress.WorkflowSend[agent.Approval](c, serviceName, a.ID, "Approve").Send(ctx, a.Approval())
```


### worker が長く落ちていると Restate の再開が遅れる

上の調査で worker を数分止めている間、Restate Server は invocation の再試行を続けていました。`sys_invocation` を見ると、再試行は 11 回目で、次の再試行は 40 秒後でした。

```bash
curl -s 127.0.0.1:9070/query -H 'content-type: application/json' -H 'accept: application/json' \
  -d '{"query":"SELECT id, status, retry_count, next_retry_at FROM sys_invocation WHERE target_service_key = '\''restate-2'\''"}'
```

再試行の間隔は延びていくので、worker を戻してもすぐには再開しません。デプロイで worker が数分いなくなる環境では、`WithInvocationRetryPolicy` で設定する再試行ポリシーを見直すことになります。今回は既定値のままで、調整は試していません。

### LLM の入出力を記録する容量

モデルの応答は、そのまま step の結果として記録しているので再開したときに同じ応答が必要です。

Temporal はそれに加えて、activity の入力も event history に記録します。今回の `GenerateTurn` は会話の履歴を丸ごと入力に用いるので、ターンごとにそれまでの履歴全体が history に積まれまれてしまいます。合計の容量サイズは、ターン数のおおよそ 2 乗で増えます。Temporal Server の既定の上限は、1 つの payload が 2 MB、1 つの workflow の history が 50 MB です。history は 10 MB で警告が出ます。値は Temporal Server の `common/dynamicconfig/constants.go` で確認しました。

Restate の `restate.Run` と DBOS の step は、closure の結果を記録します。closure が参照している会話の履歴は step の入力として記録されません。今回のサンプルでは、各エンジンの記録のサイズは測っていません。長い調査では、履歴を外部に置いて参照だけを step に渡す方法があります。これも今回は試していません。

### トークンの集計が実際より少なく出る

シナリオ 1 の run は、report では 5 ターン 6,000 トークンでした。ledger を見ると、モデルは 6 回呼ばれています。スタブは 1 回 1,200 トークンなので、実際には 7,200 トークン分を消費しています。

report の集計は、記録済みの step の結果を足しているだけです。記録される前に落ちた呼び出しは、loop からは見えません。前回の記事のトークン予算も同じ作りなので、再実行される分は予算から漏れます。厳密に数えるなら、モデル API の利用量のように、step の外で記録される値を使う必要があります。


## まとめ

結果のサマリです。

- 3 つとも、記録済みの step は再実行せず、記録前に落ちた step だけを再実行した
- そのため、記録前に落ちたモデル呼び出しはトークンをもう一度消費する
- 副作用のある tool は 3 つとも二重に実行されうる。防ぐのは idempotency key
- 承認待ちは、Temporal と Restate では Server が持ち、DBOS では worker のプロセスが持つ
- 再開までの時間は、Temporal は heartbeat timeout、Restate は Server の再試行間隔、DBOS は worker の起動で決まる
- 必要なインフラという面ではそれぞれ異なり、Temporal と Restate はサーバを動かし、DBOS は PostgreSQL だけで動きます

違いが出たのは、承認待ちの間に待機状態を持つ場所と、再開までの時間でした。

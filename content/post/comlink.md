---
title: "Kotlin 製 Android ターミナルアプリとセッションを維持し続ける Rust 製サーバの開発"
description: "Rust のサーバ側エージェントと Kotlin の Android アプリからなるリモートターミナル comlink を作りました。シェルを SSH 接続から切り離してデーモンに持たせ、回線が切れても、デーモンやサーバが再起動しても、セッションを元に戻せるようにした設計を紹介します"
date: 2026-12-05T12:00:00+09:00
tags: ["Rust", "Android", "Kotlin", "SSH", "Terminal"]
categories: ["Rust", "Android", "Tools"]
draft: false
---

こんにちは。[ジェダイパンくず🍞](https://x.com/jedipunkz) です。

最近サブスマホとして Galaxy Fold8 を購入しました。ポケットに入れて出かけ出先で広い画面が扱えるのでこれができたら Android 用のターミナルアプリを開発しようと思っていました。

開発したのは comlink というソフトウェアです。フロントエンドは Kotlin 製の Android App でバックエンドが Rust 製の PTY 管理するサーバーです。アプリを落としても通信が途絶えても開き直せばサーバーがセッション管理をしているのでどこから接続し直しても元から起動していた Claude Code などの作業を継続できます。

https://github.com/jedipunkz/comlink

マルチプレクサを挟めばシェルは残りますが接続し直すたびに SSH でログインしてセッションをアタッチし直す必要があります。スマホのソフトウェアキーボードでそれをするのも不便です。

comlink はこれを 1 つのシステムにまとめたものです。サーバ側のエージェントがシェルを持ち、Android アプリはそれを表示するだけにしました。この記事では comlink の構成と、セッションを消さないための仕組みを紹介します。


## 構成

comlink は 2 つのプログラムからなります。サーバで動く Rust のエージェント `comlink-agent` と、スマホで動く Android アプリです。

```mermaid
flowchart LR
  subgraph phone["Android アプリ"]
    ui["Kotlin + Jetpack Compose<br/>描画・入力・ライフサイクル"]
    core["Rust core (comlink-core)<br/>SSH・プロトコル・VT"]
    ui -- "JNI (UniFFI)" --> core
  end

  cli["comlink-cli<br/>同じ Rust core"]

  subgraph server["サーバ"]
    sshd["sshd"]
    bridge["comlink-agent bridge<br/>接続ごとに 1 プロセス"]
    daemon["comlink-agent daemon<br/>ユーザーごとに 1 プロセス"]
    panes["session → window → pane<br/>pane ごとに PTY"]
    saved[("state/<br/>保存した状態")]
    sshd -- "exec channel" --> bridge
    bridge -- "Unix socket" --> daemon
    daemon --> panes
    daemon --> saved
  end

  core -- "SSH" --> sshd
  cli -- "SSH" --> sshd
```

リポジトリは Cargo の workspace と Android の Gradle プロジェクトに分かれています。

| crate / ディレクトリ | 役割 |
|---|---|
| `crates/comlink-agent` | サーバ側。シェルを持つ `daemon` と、SSH から実行される `bridge` |
| `crates/comlink-core` | アプリと CLI が共有するクライアントのロジック。SSH、プロトコル、端末エミュレーション |
| `crates/comlink-proto` | クライアントとエージェントの間のプロトコル |
| `crates/comlink-ffi` | Rust core を Kotlin から呼ぶための UniFFI バインディング |
| `crates/comlink-cli` | コマンドラインのクライアント |
| `android/` | Android アプリ (Kotlin + Jetpack Compose) |

### エージェントは daemon と bridge の 2 役

`comlink-agent` は 1 つのバイナリで、サブコマンドで役割が変わります。

| サブコマンド | 寿命 | 役割 |
|---|---|---|
| `comlink-agent daemon` | 常駐。ユーザーごとに 1 つ | PTY とセッションを持つ。状態を保存し、次の起動で戻す |
| `comlink-agent bridge` | クライアントの接続ごとに 1 つ | sshd が exec channel で起動する。標準入出力をデーモンの Unix ソケットにつなぐ。デーモンがいなければ起動する |
| `comlink-agent resume-exec` | 起動したプログラムに置き換わる | 再起動後の起動コマンドを登録してから、プログラムを exec する |

シェルを持っているのは daemon です。SSH 接続が切れて終わるのは bridge だけなので、シェルは残ります。

daemon はネットワークのポートを開けません。Unix ソケットは mode 0700 のディレクトリに置き、接続を受けるたびに `SO_PEERCRED` で相手の UID が自分と同じかを確かめます。サーバに必要なのは sshd と `comlink-agent` のバイナリだけです。つまり、Android App 側で SSH ログインする際に `comlink-agent bridge` コマンドを実行するだけでセッションを管理・維持することができます。

### トランスポートに SSH を選んだ理由

設計の途中までは、TLS + WebSocket で独自のペアリングをする案でした。最終的に SSH に変えています。理由は次の 3 つです。

- 認証、暗号化、ホストの検証を SSH に任せられる。comlink で TLS、証明書のピン留め、ペアリングのプロトコルを持たなくてよい。セキュリティのケアも ssh に任せられます。
- 新たなポートで待ち受け無くて良い。
- exec channel で bridge を起動する方式なら、sshd が `AllowStreamLocalForwarding no` でソケット転送を禁じていても動く。クライアントがソケットのパスを知る必要もなく、デーモンの起動もついでにできる

代わりに、つなぎ直すたびに SSH のハンドシェイク (TCP、鍵交換、認証で 3 から 4 往復) がかかります。後で書くように、つなぎ直した後の画面の復元は軽いので、許容できると判断しました。

### Android アプリは Kotlin、ロジックは Rust

Android の UI まで Rust で書く案も考えましたが、やめました。ターミナルではソフトウェアキーボード (IME) の扱いが重要で、`InputConnection` などの Android framework の API が必要です。Rust の UI ツールキットは Android の IME への対応が弱く、JNI 越しに framework の API を呼ぶとコードが大きくなります。

そこで、SSH、プロトコル、端末エミュレーション、再接続は Rust の `comlink-core` に置き、UniFFI で Kotlin のバインディングを生成しました。Kotlin 側は描画、入力、通知、ライフサイクルだけを受け持ちます。同じ `comlink-core` を CLI も使うので、ロジックのテストはデスクトップで済みます。

アプリの端末の画面は、Compose ではなく `Canvas` に描くカスタム `View` です。Compose には独自の `InputConnection` を差し込む公開 API がないためです。日本語入力用に、IME 入力と直接入力を切り替えるキーも付けています。

## 接続が切れたときの復元

接続が切れてもシェルは daemon の中で動き続けています。つなぎ直したときに、切れている間の出力をどう渡すかが問題になります。

daemon はペインごとに、PTY の出力の 1 バイトごとに単調増加する 64 bit の offset を振っています。直近の出力は ring buffer (既定で 4 MiB) に offset 付きで持っています。さらにサーバ側にも端末のモデル (`vt100` crate) を持っていて、今の画面の状態を常に再現できます。

クライアントは最後に受け取った offset を付けて `Attach` を送ります。daemon は offset が ring buffer に残っているかで、返し方を変えます。

```mermaid
sequenceDiagram
  participant C as クライアント
  participant D as daemon (pane)
  C->>D: Attach { session_id, pane_id, last_offset }
  alt last_offset が ring buffer に残っている
    D-->>C: Attached { mode: Incremental }
    D-->>C: Output [last_offset, 現在)
  else 古すぎる、またはクライアントに状態がない
    D-->>C: Attached { mode: Snapshot }
    D-->>C: Snapshot (画面・カーソル・モード・スクロールバック)
  end
  D-->>C: 以降のライブ出力
```

- 差分: 切れていた間の出力だけを送る。欠けがなく、送る量も少ない
- スナップショット: サーバ側の端末モデルから、画面、カーソル、入力モード、最大 2,000 行のスクロールバックを組み立てて送る

サーバ側に端末のモデルがあるので、何日つながっていなくても、スナップショットは必ず作れます。
切れている間に打ったキー入力は、クライアント側で 4 KiB まで溜めておき、`Attach` の確認後に送ります。

## daemon やサーバが再起動したときの復元

接続が切れるのとは別に、daemon 自体が止まる場合があります。バイナリの更新、クラッシュ、OS の再起動です。

### プロセスは残さず、状態を保存する

最初の設計では、セッションごとに PTY を持つ holder プロセスを置き、daemon が再起動しても holder が生き残る方式でした。この方式は daemon の再起動ではプロセスを残せますが、OS の再起動や holder 自体のクラッシュには対応できません。holder との間のプロトコルと、その版管理も必要になります。

そこで方式を変えて、プロセスは残さず、状態をディスクに保存して起動時に作り直すことにしました。daemon の再起動も OS の再起動も、同じ処理で扱えます。

| 対象 | 保存するもの |
|---|---|
| `state/layout` | セッション、ウィンドウ、ペインの分割レイアウト、アクティブなウィンドウとペイン、ID のカウンタ |
| `state/panes/<id>` | ペインのサイズ、作業ディレクトリ、再起動後の起動コマンド、終了コード、画面とスクロールバックのスナップショット |

- 保存の間隔は 10 秒。出力があったペインのファイルだけを書く。`SIGTERM` と `SIGINT` を受けたときは全部を書いてから終わる
- `SIGKILL` やクラッシュで失うのは、最大で直近 10 秒の出力
- ファイルは一時ファイルに書いてから rename で置き換える。mode は 0600、ディレクトリは 0700
- 作業ディレクトリは Linux の `/proc/<pid>/cwd` から取る。Linux 以外では `$HOME` で起動する

### 起動時の復元の流れ

```mermaid
flowchart TD
  start["daemon 起動<br/>daemon.lock を取得"] --> layout{"state/layout を読める?"}
  layout -- "ファイルがない" --> empty["空で起動"]
  layout -- "読めない / 未知の版" --> rename["layout.unreadable に rename<br/>空で起動"]
  layout -- "読める" --> panes["ペインごとに保存した<br/>スナップショットを端末モデルに流す"]
  panes --> exited{"保存時に終了済み?"}
  exited -- "yes" --> keep["終了状態のまま戻す<br/>プロセスは起動しない"]
  exited -- "no" --> resume{"起動コマンドが<br/>登録されている?"}
  resume -- "yes" --> cmd["$SHELL -c '登録コマンド'<br/>終わったら exec $SHELL"]
  resume -- "no" --> sh["保存した作業ディレクトリで<br/>シェルを起動"]
  cmd --> accept["クライアントの受付開始"]
  sh --> accept
  keep --> accept
  empty --> accept
  rename --> accept
```

復元したペインには `-- restored --` という区切り行を入れてから、プログラムを起動します。つないでいたクライアントは接続が切れたことを検知して自動で再接続し、スナップショットで画面を受け取ります。

## セキュリティ面で決めたこと

SSH を使うことでサービスを外部に公開せずに済ませる事以外に次のことを決めました。

- ホスト鍵は初回接続時に fingerprint を見せて確認する (TOFU)。鍵が変わったホストには接続せず、「それでも続ける」ボタンも置かない。鍵の種類を変えて初回接続のように見せる中間者攻撃を防ぐため、登録済みの鍵と違えば種類に関係なく拒否する
- Android アプリは端末ごとに Ed25519 の鍵ペアを生成する。秘密鍵とパスワードは Android Keystore に置いた AES 鍵で暗号化して保存する
- bridge から起動した daemon には、bridge の環境変数のうち allowlist にあるものだけを渡す。`SSH_AUTH_SOCK` はセッションに渡さない。渡すと、daemon を起動した SSH 接続の ssh-agent を、すべてのセッションが使えてしまうため
- リモートのプログラムからのクリップボードの読み取りは常に拒否する

## 使い方

### サーバ

Rust でビルドし、パスが通った箇所にバイナリを配置します。

```sh
git clone https://github.com/jedipunkz/comlink && cd comlink
make install # Makefile では ~/.bin/ 配下においていますが他のパスでも構いません
```

非対話の SSH セッションの `PATH` に `comlink-agent` が入っていれば準備は終わりです。daemon は最初の接続で bridge が起動します。systemd で `KillUserProcesses=yes` のホストでは、ログアウトでプロセスが殺されるので `loginctl enable-linger` を実行しておきます。

### Android アプリ

Android 8.0 以降で動きます。GitHub Releases の APK を直接インストールします。

https://github.com/jedipunkz/comlink/releases/download/android-latest/comlink.apk

1. 鍵の画面で秘密鍵を管理することが可能。パスワード認証にも対応
2. ホスト名、ポート、ユーザーを入れてホストを追加する
3. セッションを開き新たなセッションを作成。複数のセッションを作成可能
4. セッションに入るとタブで複数の端末を開くことが可能。

### CLI

Android アプリ以外に通常の PC でもアプリのセッションを開けるよう CLI も用意しています。

```sh
comlink-cli --ssh me@server new --name work     # 作成して attach (detach: Ctrl-])
comlink-cli --ssh me@server list                # セッションとペインの一覧
comlink-cli --ssh me@server attach 1
comlink-cli --ssh me@server split 1 --down      # 分割して新しいペインに attach
```


## まとめ

Fold8 を購入したので Claude 公式アプリではなくターミナルを開きたいと思って開発しました。すでにこの comlink 自体の開発を comlink を使って開発し始めています。サーバー側にセッションが維持され続けるので通常のターミナルアプリを開いて Claude Code を開くような手間が一切無く、且つターミナルアプリとしても利用出来て個人的には作った価値があったなとおもっています。

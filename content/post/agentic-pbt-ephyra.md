---
title: "property-based testing ライブラリ Datadog Ephyra の紹介と自作 Rust ツールでの実践"
description: "Datadog が公開した agentic property-based testing ライブラリ Ephyra のブログとエージェント向け手順書を読み、人は property だけを書き generator の改良は Claude Code に任せる、という分担を自作の Rust ツール gm で試しました"
date: 2026-12-13T12:00:00+09:00
tags: ["Rust", "Property-Based Testing", "Ephyra", "Claude Code"]
categories: ["AI", "Rust"]
draft: false
---
こんにちは。[ジェダイパンくず🍞](https://x.com/jedipunkz) です。

最近の自分は、コーディングを AI エージェントに完全にお任せしています。ただ、コードとテストの両方をエージェントに書かせると、テストが実装をなぞるだけになり、これでいいのかという感覚がありました。テストが通っても、仕様を満たしている保証にはならないのではないか、と。

この問題への答えになりそうなのが、2026 年 11 月 24 日に Datadog が公開したブログ [Ephyra: A new agentic property-based testing library to find the bugs you missed](https://www.datadoghq.com/blog/ai/agentic-property-based-testing-with-ephyra/) です。人は「常に成り立つべき性質」だけを書き、テストの入力を作る generator はコーディングエージェントに書かせて、テストの結果を見ながら改良させる、という内容です。


この記事でやったことは次のとおりです。

1. Ephyra のブログと、エージェント向けの手順書 `STARTUP.md` を読み、内容をまとめた
2. 自作の Rust 製ツール [gm](https://github.com/jedipunkz/gm) に、Ephyra を使って 4 つの property とシンプルな generator を書いた
3. generator の改良を Claude Code に任せ、coverage と見つかったバグの数を、人が書いた generator の場合と比べた

コードは [jedipunkz/gm の ephyra/](https://github.com/jedipunkz/gm/tree/main/ephyra) に置いてあります。テストの追加と、見つかったバグ 5 件の修正は、[PR #346](https://github.com/jedipunkz/gm/pull/346) で 1 commit ずつ見られます。


## Ephyra のブログの要約

### Ephyra とは

Ephyra は、Datadog が研究プロジェクトとして公開した property-based testing のライブラリです。Rust で書かれていてリポジトリは [datadog-labs/ephyra](https://github.com/datadog-labs/ephyra) です。Datadog のサポート対象の製品ではありません。

### property-based testing とは

普段書く単体テストでは、「入力が X なら出力は Y」という例を 1 つずつ書きます。property-based testing では、例の代わりに、どんな入力でも成り立つべき性質を書きます。この性質を property と呼びます。

そして公式のブログが例に挙げているのはソートです。ソートした結果は小さい順に並んでいて、重複した値も含め元の要素がすべて残っていなければなりません。この要件 2 つが property です。ライブラリはランダムな配列を大量に作り、そのすべてで 2 つの property が成り立つかを確かめます。

property-based testing のライブラリは、次の 3 つで形成されています。

- generator は、テストの入力をランダムに作る
- checker は、作った入力ごとに property が成り立つかを確かめる
- shrinker は、property が成り立たなかった入力を成り立たないまま小さくする

property が成り立たない入力を反例と呼びます。ランダムに作った反例は大きく複雑なことが多いので、shrinker が小さくします。たとえば 50 個の要素の配列で失敗したら失敗が再現する限り要素を減らし 2 個まで縮めます。反例が小さいほど、原因を探しやすくなります。

### 難しいのは generator を作ること

ブログによると、property-based testing の障壁は、良い generator を作るのに時間と専門知識が要ることです。たとえば SQL のデータベースをテストする場合、ランダムな文字列のほとんどは SQL として正しくないので、構文解析の段階で弾かれます。query の最適化や実行のような奥のコードまで入力を届けるには、generator が文法として正しい SQL を作る必要があります。

generator の入力がどこまで届いているかは、coverage で測ります。

### Ephyra の分担

Ephyra は、generator を作る作業をコーディングエージェントに任せます。

- 人は property を書く。必要なら generator に制約を加える
- エージェントは generator を書き、テストの実行結果を見て改良し続ける
- Ephyra のライブラリはテストを実行し、見つかった失敗の triage を手伝う

triage は見つかった失敗が本物のバグか、テストの誤りか、仕様どおりの動作かを判定し同じ原因の失敗をまとめる作業です。エージェントが generator を改良してテストを実行する 1 回分をラウンドと呼びます。

### 結果

ブログによると、Datadog は、広く使われていてテストも充実している 26 の OSS でそれまで知られていなかったバグを 535 件見つけて報告したと言っています。

SQLite での実験では、37 ラウンドの改良で、SQLite のソースコードの coverage が上がりました。エージェントはラウンドごとに generator が作れる SQL の機能を増やし新しい機能を足すたびにその機能のバグや既存の機能と組み合わせたときのバグが見つかりました。

ブログが例に挙げているバグの一部です。

| 対象 | 内容 |
|---|---|
| SQLite | 3 つの DELETE 文を実行すると、データベースが壊れていると報告される |
| OCaml | 網羅的でない match が、`Match_failure` の例外を出さずに不正なアドレスへ飛ぶ |
| PostgreSQL | 670 byte の query の構文解析に、約 100GB のメモリを使う |
| DuckDB | `LIMIT 1` を付けた query が 3 行を返す |

データベースのテストでは、正しい結果を別に用意するのが困難です。そこでブログでは TLP (Ternary Logic Partitioning) という性質を使っています。SQL の条件式は TRUE、FALSE、NULL のどれかになるので、テーブルのどの行も、条件 p が TRUE になる行、FALSE になる行、NULL になる行のどれか 1 つに入ります。そのため、`WHERE p`、`WHERE NOT p`、`WHERE p IS NULL` の 3 つの query の結果を合わせると条件のない query の結果と一致するはずです。この方法なら正しい結果を知らなくても 3 つに分けた結果と元の結果を比べるだけでバグを見つけられます。

### ブログが認めている限界

ブログは、これまでの実験は一般的な property-based testing の手順で行ったもので、Ephyra のライブラリの設計が効果を上げているかどうかはまだ確かめていない、と書いています。今後の課題として、次の 2 つが挙がっています。

- 信頼性、コスト、汎用性を、条件をそろえて比べる実験
- generator だけでなく、テストの実行の仕方全体をエージェントに最適化させること

## STARTUP.md を読む

Ephyra のリポジトリには、エージェント向けの作業手順書 [STARTUP.md](https://github.com/datadog-labs/ephyra/blob/main/STARTUP.md) があります。STARTUP.md によると作業の目的は本物のバグを見つけることです。見つけたバグ毎にバグを再現する小さな入力と、修正したバグが再発しないことを確かめるテストを残します。API の説明は README と API.md に分けてあり STARTUP.md はエージェントの作業手順だけを決めています。この記事では、Claude Code にこの STARTUP.md をそのまま渡しました。

### 正しさの基準を先に決める

generator を書く前に、何が正しいのかを決めます。正しさの根拠は、ドキュメントの一文、型、既存のテスト、プロジェクトが準拠すると明記している標準、または「クラッシュしない」「データを失わない」といった普遍的なルールから取ります。

テストの結果が正しいかを判定する基準を oracle と呼びます。STARTUP.md には、バグを見つけやすい oracle が手間の少ない順に挙がっています。

| oracle | 例 |
|---|---|
| Crash | 仕様上は受け付けるはずの入力を与えたとき、panic, abort, hang が起きる|
| Round trip | データを別の形に変換して元に戻すと最初のデータと一致する。 |
| Reference model | 同じ仕様を、遅くてもよいので単純で明らかに正しい形で書いた別の実装を用意し、テスト対象と結果が一致するかを確かめる。たとえば、高速化した自作のソートの結果を、標準ライブラリのソートの結果と比べる |
| Invariant | データを操作するたびに、常に成り立つべき条件が保たれているかを確かめる。たとえば、要素を追加・削除した後も、配列がソート済みで、要素の重複や欠落がない |
| Metamorphic | 同じ結果を返すはずの 2 つの入力を用意し、結果を比べる。正しい結果そのものは知らなくてよい。たとえば、データベースで index を使う query と使わない query は、同じ行を返すはずである |

### generator の書き方と、テストがすべて通ったときにすること

- generator は、仕様上有効な入力だけを、最初から組み立てる。STARTUP.md はこの作り方を valid by construction と呼んでいる。たとえば URL をテストするなら、ランダムな文字列を作って URL として正しくないものを捨てるのではなく、scheme、ホスト名、パスを別々に作ってつなげる。ランダムに作ってから捨てる方式では、作った入力の大半が捨てられ、テストに使われない
- 状態を持つ対象では、操作の列を入力にし、各操作の後で状態を確かめる
- テストが全部通ったら、generator がまだ作っていない種類の入力を 1 つずつ足し、足す前後で coverage を測る
- 同じコードに別の oracle を足す。Ephyra のケーススタディでは、新しい oracle を足したテストは、最初の実行で失敗することが多かった

### エージェントへの禁止事項

- 既存のテストを編集・削除しない。テストを通すために property を弱めない
- テストを通すために、テスト対象のコードを変えない。修正を頼まれたら、先に失敗するテストを書く
- ユーザーに頼まれない限り、upstream に報告しない

エージェントにテストを書かせたときに起きやすいのは、テストを弱めて通すことと、実装に合わせてテストを書くことです。STARTUP.md は、この 2 つを禁じています。

## 自作のツール: gm で試してみる

検証の対象には自分の自作ツールの [gm](https://github.com/jedipunkz/gm) を使いました。gm は、ghq と同じようにリポジトリを 1 つのディレクトリ構造の下に置き、fuzzy finder で選んだリポジトリへ移動するツールです。gm は Rust で書かれていて、Ephyra も Rust のライブラリなのでそのまま組み合わせられます。

gm には、proptest というライブラリを使った property-based testing のテストが既にあります。

| gm の機能 | 既存の property が確かめていること |
|---|---|
| リポジトリの指定を URL に直す。`u/r` や `git@github.com:u/r.git` のような省略形も受け付ける | どんな文字列を渡しても異常終了しない。直した URL から決めた保存先が、gm がリポジトリを置くディレクトリの外に出ない。URL を文字列に戻して読み直すと、元の URL と一致する |
| fuzzy finder の検索。入力した文字列をリポジトリ名から探す | 見つかったときに返す位置が、リポジトリ名の中にあり、入力した文字を指している |

コードでは、前者が `normalize_url`、後者が `substring_match` と `find` という関数です。

gm に元からある検索の property は文字列が見つかったときに返す位置が正しいかを確かめています。しかし、リポジトリ名に含まれている文字列を検索が見つけ損ねないかは確かめていません。STARTUP.md には「同じコードに別の oracle を足す」とあるので、今回はこの点を確かめる property を追加しました。ほかにも 3 つの property を追加し、どれも元からある property と重ならないものを選びました。4 つの property の内容は、次の節で説明します。

テストは gm の中ではなく、別の crate `ephyra/` に置きました。STARTUP.md に「プロジェクトの manifest や lock ファイルを、聞かずに変えない」とあるためです。`ephyra/` は独自の workspace を持つ crate で、gm の `Cargo.toml` と `Cargo.lock` は変わりません。`ephyra/` は gm をライブラリとして外から呼び出すので、テストできるのはパブリック関数と型だけです。

```toml
[package]
name = "gm-ephyra"
version = "0.0.0"
edition = "2024"
publish = false

[workspace]

[dev-dependencies]
ephyra = "0.0.1"
gm = { path = ".." }
serde_json = "1.0.151"

[profile.release]
debug-assertions = true
overflow-checks = true
```

`[profile.release]` の 2 行も STARTUP.md の指示です。多くのバグは、最初に `debug_assert!` の失敗や整数の overflow として現れるので、release build でも両方を有効にします。

## property を人が書く

ここからが人が行う作業となります。。`ephyra/tests/properties.rs` に、4 つの property とシンプルな generator を書きました。以下では、4 つの property に P1〜P4 の番号を付けて呼びます。generator はわざとシンプルにしてあります。この generator をベースラインと呼び、後で Claude Code に改良させます。

### P1: 訪問履歴のファイルを読み直すと、書いた値が返る

gm は、リポジトリを訪れた回数と最後に訪れた時刻を `frecency.json` に保存しています。このファイルに書かれた内容を `History::open` で読むと、同じ値が返る、という property です。

```rust
// P1: whatever is in frecency.json, History::open reads back the same visits.
#[ephyra::test(gen = gens::vec((
    gens::string(),
    gens::int(i64::MIN..=i64::MAX),
    gens::int(i64::MIN..=i64::MAX),
)))]
fn history_reads_back_what_was_written(visits: Vec<(String, i64, i64)>) {
    let mut model = HashMap::new();
    let mut body = serde_json::Map::new();
    for (path, count, last) in &visits {
        model.insert(path.clone(), Visit { count: *count, last: *last });
        body.insert(path.clone(), serde_json::json!({"count": count, "last": last}));
    }
    let file = write(&serde_json::Value::Object(body).to_string());
    let history = History::open(&file);
    std::fs::remove_file(&file).unwrap();
    for (path, want) in &model {
        assert_eq!(history.visit(path), *want, "visit({path:?})");
    }
}
```

`write` は一時ファイルに書き出して、そのパスを返す小さな関数です。

### P2: URL に直した結果をもう一度直しても、変わらない

`normalize_url` は、`u/r` や `git@github.com:u/r.git` のような省略形を、完全な URL に変換します。変換した結果をもう一度 `normalize_url` に渡しても、同じ URL が返るはずです。

```rust
// P2: normalizing a URL that normalize_url returned gives the same URL back.
#[ephyra::test(gen = (gens::string(), gens::bool()))]
fn normalize_url_is_idempotent(input: (String, bool)) {
    let (reference, ssh) = input;
    if let Ok(url) = normalize_url(&reference, ssh) {
        assert_eq!(normalize_url(&url.to_string(), ssh), Ok(url), "from {reference:?}");
    }
}
```

### P3: リポジトリ名に含まれる文字列は、検索で必ず見つかる

`substring_match` は、fuzzy finder で入力した文字列が、リポジトリ名にそのまま含まれている位置を返します。コードでは、リポジトリ名を text、入力した文字列を query と呼んでいます。text の途中に query を埋め込めば、`substring_match` は必ず見つけるはずです。

```rust
// P3: a query typed as it appears in the label is always found.
#[ephyra::test(gen = (gens::string(), gens::string(), gens::string()))]
fn substring_match_finds_an_embedded_query(input: (String, String, String)) {
    let (before, query, after) = input;
    let text = format!("{before}{query}{after}");
    assert!(
        substring_match(&text, &query.to_lowercase()).is_some(),
        "{query:?} in {text:?}"
    );
}
```

### P4: 訪問回数が増えてもスコアは下がらず、時間が経ってもスコアは上がらない

`Visit::score` は、訪れた回数と経過時間からスコアを計算します。訪れた回数が増えればスコアは下がらず、時間が経てばスコアは上がらないはずです。

```rust
// P4: more visits never lower the score, and time passing never raises it.
#[ephyra::test(gen = (
    gens::int(0i64..=1 << 20),
    gens::int(0i64..=1 << 20),
    gens::int(1i64..=UNIX_2100),
    gens::int(1i64..=UNIX_2100),
    gens::int(0i64..=1 << 32),
))]
fn visit_score_is_monotonic(input: (i64, i64, i64, i64, i64)) {
    let (count, extra, last, now, elapsed) = input;
    let visit = Visit { count, last };
    let score = visit.score(now);
    let busier = Visit { count: count + extra, last };
    assert!(busier.score(now) >= score, "count {count} -> {}", count + extra);
    assert!(visit.score(now + elapsed) <= score, "now {now} -> {}", now + elapsed);
}
```

時刻の範囲は、2100 年までの Unix 秒に絞りました。その上限が `UNIX_2100` です。gm が `score` に渡す `now` は現在時刻なので、STARTUP.md の「valid by construction」に従い、実際に渡されうる範囲の値だけを作ります。

### ベースラインの結果

```sh
cd ephyra
EPHYRA_REPORT_JSON=report.jsonl cargo test -- --test-threads=1
```

4 つとも通りました。

| property | 確かめていること | 試した入力 | 重複を除いた入力 | 捨てた入力 |
|---|---|---|---|---|
| P1 | 訪問履歴のファイルを読み直すと、書いた値が返る | 10,000 | 9,159 | 0 |
| P2 | URL に直した結果をもう一度直しても、変わらない | 10,000 | 8,689 | 0 |
| P3 | リポジトリ名に含まれる文字列は、検索で必ず見つかる | 10,000 | 9,994 | 0 |
| P4 | 訪問回数が増えてもスコアは下がらず、時間が経ってもスコアは上がらない | 10,000 | 10,000 | 0 |

Ephyra は、入力を 1 つ作るたびに size という数を決めて、generator に渡します。size は、その回に作る文字列や配列の長さの上限です。長さを指定していない `gens::string()` と `gens::vec()` は、0 以上 size 以下の長さをランダムに選びます。

size は最初は 0 で、試行の回数が増えるにつれて大きくなります。ただし増え方はゆっくりです。試行に 0 から番号を振ると、番号 i の試行の size は log2(i + 1) の整数部分です。既定の 10,000 回の試行では、size は最大でも 13 にとどまります。

そのため、ベースラインの generator が作る文字列は最大 13 文字、訪問履歴は最大 13 件です。長い文字列や件数の多い訪問履歴は作られません。

### 先に知っていたこと

property を書くために gm のコードを読んでいて、バグかもしれない箇所に 2 つ気づきました。

- `Visit::score` は `now - self.last` を計算する。`frecency.json` に極端な値の `last` が書かれていると、debug build では overflow で panic するかもしれない
- `substring_match` は query を 1 文字ずつ比べる。小文字にすると文字数が変わる文字では、見つけ損ねるかもしれない

Claude Code のセッションには、この 2 つを伝えていません。とはいえ私が先に知っていたことは事実なので、結果を読むときはこの点を差し引いてください。

## generator を Claude Code に任せる

### ラウンドの進め方

generator の改良は、Claude Code のサブエージェントに任せました。サブエージェントは、私とのそれまでの会話を引き継がない、新しいセッションです。渡した指示の要点は次のとおりです。

- STARTUP.md、README、API.md の順に読み、STARTUP.md の手順に従う
- 変えてよいのは generator だけ。property の本体と `assert` は変えない。新しい oracle は、期待する動作の根拠を書いたうえで、別のファイル `tests/extra.rs` に足してよい
- gm 本体と、gm の `Cargo.toml` と `Cargo.lock` は変えない。commit、push、issue と PR の作成もしない
- property が失敗したら、STARTUP.md の表で triage する。本物のバグなら、shrink 後の反例を、通常の単体テストとして `tests/regressions.rs` に残す
- 5 ラウンドで、1 ラウンドは約 15 分にする

1 ラウンドでさせることは次のとおりです。

1. coverage レポートを読み、generator の入力が届いていないコードや、generator が作っていない形の入力を探す
2. generator に 1 つだけ機能を足す
3. property を実行する
4. `notes.md` に、足した機能、coverage、失敗の有無を記録する

coverage は、Ephyra の `coverage` feature と `-C instrument-coverage` で取ります。テストの crate と gm は別の crate なので、`EPHYRA_COVERAGE_FILTER=gm` を指定して、gm のコードだけを数えさせます。エージェントは、この設定を `ephyra/.cargo/config.toml` に書きました。

```toml
[build]
rustflags = ["-C", "instrument-coverage"]

[env]
LLVM_PROFILE_FILE = { value = "target/profraw/%m_%p.profraw", relative = true }
EPHYRA_COVERAGE_FILTER = "gm"
RUST_TEST_THREADS = "1"
```

テストの実行と report の読み方は、ベースラインの結果と同じです。関数の coverage は report の JSON に含まれます。行の coverage は、`EPHYRA_COVERAGE_HTML` に書き出し先のディレクトリを指定すると、HTML のページで見られます。

### ラウンドごとの記録

coverage の数は、テストのバイナリに含まれる gm の関数 43 個のうち、テストの実行中に呼ばれた関数の数です。4 つの property の合計で数えています。

| ラウンド | 足した generator の機能 | coverage (関数) | 見つかった失敗 |
|---|---|---|---|
| 0 (ベースライン) | なし | 40 / 43 | なし |
| 1 | P2: URL に直す処理の説明にある 5 つの書き方から、入力を組み立てる | 42 / 43 | バグ 1 (P2)、バグ 2 (P3) |
| 2 | P3: 小文字にしたときの変わり方が特殊な文字 (`Σ`、`İ` など) を混ぜる | 42 / 43 | バグ 3 (P3) |
| 3 | P4: 最後に訪れた時刻に、i64 の全範囲の値と、スコアの段階が切り替わる境目の値を使う | 42 / 43 | バグ 4 (P4) |
| 4 | P1: JSON で escape が必要な文字、i64 の端の数値、最大 64 件の訪問履歴を作る | 42 / 43 | なし |
| 5 | 新しい oracle を 3 つ `tests/extra.rs` に足す | 42 / 43 | バグ 5 (訪問回数を 1 増やす処理の oracle) |

ラウンド 0 では、URL に直す処理のうち、`git@host:path` の形と `host/path` の形を扱うコードに、入力が 1 度も届いていませんでした。ラウンド 1 でこの 2 つの形を作るようにしたので、coverage が増えました。

ラウンド 2 以降は、coverage が増えていません。届いていなかったコードがほとんど残っていなかったためです。そこでエージェントは、すでに届いているコードに、それまで作っていなかった形の入力を渡す方向に切り替えました。バグ 3〜5 は、この方向で見つかりました。

また、エージェントは、ラウンド 1 から試行の回数を、1 つの property につき 100,000 回に増やしました。ベースラインの 10,000 回の 10 倍です。

エージェントがラウンド 2 で書いた generator を抜粋します。P3 の query などを作るものです。

```rust
/// 小文字への変わり方が、1 文字対 1 文字でない文字や、前後の文字で変わる文字
const CASE_CHARS: &[char] = &[
    'Σ', 'σ', 'ς', 'İ', 'ı', 'I', 'i', '\u{212a}', 'k', 'K', 'ß', 'ẞ', 'ǅ', 'ǆ', 'Ǆ', 'ﬀ',
    // ...
];

fn label_piece(g: &mut Source) -> String {
    match g.int(0u8..=9) {
        // 6 割: CASE_CHARS から 6 文字まで
        0..=5 => text(g, CASE_CHARS, 6),
        // 1 割: gm のリポジトリ名の一部
        6 => g
            .pick(&["github.com/", "github.com/x/", "/", "github.com/jedipunkz/gm", ""])
            .to_string(),
        // 3 割: ベースラインと同じランダムな文字列
        _ => g.draw(&gens::string()),
    }
}
```

3 割はベースラインと同じ入力を残しています。ベースラインで届いていたコードに、届かなくなるのを避けるためです。

エージェントは、バグを 1 つ見つけるたびに、そのバグを起こす入力だけを generator の filter で除外し、ラウンドを続けました。既知のバグが同じ `assert` で何度も失敗すると、ほかのバグが見えなくなるためです。

## 結果

| 指標 | ベースライン | 5 ラウンド後 (エージェント) |
|---|---|---|
| coverage (関数) | 40 / 43 | 42 / 43 |
| coverage (行) | 282 / 310 | 297 / 310 |
| 1 つの property の試行回数 | 10,000 | 100,000 |
| 見つかった本物のバグ | 0 | 5 |
| トークン量 | なし | 出力 約 8 万。入力 約 960 万で、うち約 915 万は cache から読んだ分 |
| 所要時間 | 未計測 | 34 分 |

エージェントは、5 件の失敗をすべて本物のバグ (Real bug) と判定しました。判定ごとに、期待する動作の根拠として、gm のコードのコメントやテストを引用しています。

| バグ | property | shrink 後の反例 | 内容 | 期待する動作の根拠 |
|---|---|---|---|---|
| 1 | P2 | `"a?\u{85}/"` | 末尾の `/` の前に空白文字 (U+0085) があると、1 回目の変換では残り、2 回目の変換で消える | URL に直す関数のコメント。完全な URL はそのまま返す、と書かれている |
| 2 | P3 | query が `"aΣ"` | 語末の `Σ` を含む文字列が見つからない | 検索の関数のコメント。リポジトリ名に query がそのまま含まれていれば、その位置を返す、と書かれている |
| 3 | P3 | query が `"İ"` | `İ` を含む文字列が見つからない | バグ 2 と同じ |
| 4 | P4 | 最後に訪れた時刻が `-9223372032850614860` | スコアを計算するときの経過時間の引き算が overflow する | 訪問履歴を読む関数は、どんな i64 の値も受け付ける。履歴が壊れていても移動を妨げない、とコメントにある |
| 5 | E1 | 訪問回数が `9223372036854775807` (i64 の最大値) | 訪問回数を 1 増やす足し算が overflow する | バグ 4 と同じ |

それぞれの原因は次のとおりです。

- バグ 1: 空白を削ってから末尾の `/` を削るので、`/` を削った後に出てくる空白が残る
- バグ 2: 文字列全体を小文字にすると、語末の `Σ` は `ς` になる。一方、検索は 1 文字ずつ小文字にするので `σ` になり、両者が一致しない
- バグ 3: `İ` は小文字にすると 2 文字になる。検索は query とリポジトリ名を 1 文字ずつ対応させて比べるので、文字数が合わない
- バグ 4、5: どちらも、`frecency.json` に極端な数値が書かれているときにだけ起きる。そのため、深刻度は低い

「先に知っていたこと」に書いた 2 件は、どちらも見つかりました。バグ 3 (小文字にすると文字数が変わる文字) と、バグ 4 (経過時間の overflow) です。エージェントには伝えていなかったので、ヒントなしで見つけたことになります。

ただし、バグ 2 は、エージェントが改良した generator ではなく、ベースラインの generator で見つかりました。試行を 100,000 回に増やしたときに初めて見つかり、10,000 回では見つかっていません。この 1 件は、generator の改良ではなく、試行の回数によるものです。

5 件とも、gm を直して PR #346 でマージしました。マージの前に、エージェントが足した filter を外して、property を流し直しました。修正後の gm では、バグを起こしていた入力を generator が作っても、すべての property が通ります。

## 気になった点

- README には、`cargo test -- --show-output` を付けると通った property の report も表示されるとありますが、Ephyra 0.0.1 では表示されませんでした。試した入力の数は、`EPHYRA_REPORT_JSON` で report を JSON に書き出して確かめました。
- テストを別の crate にしたので、gm の中で `pub` を付けていない関数はテストできません。gm の markdown を描画する `finder::md` は crate の外から使えないので、対象から外しました。
- Ephyra には、generator が作る値の範囲と shrinker を確かめる `ephyra check` というコマンドがあります。コマンドがインストールされていなかったので、エージェントは同じ確かめ方を `tests/generators.rs` に手で書きました。

## まとめ

Datadog の Ephyra のブログと STARTUP.md を読み、「人は property だけを書き、generator の改良はエージェントに任せる」という分担を、自作の Rust ツール gm で試しました。人が書いたのは 4 つの property とシンプルな generator で、ベースラインでは 4 つとも 10,000 回の入力で通りました。

generator の改良を任せたエージェントは、5 ラウンド、34 分で本物のバグを 5 件見つけました。coverage の増加は関数 2 個分でバグの多くはすでに届いていたコードに特殊な文字や極端な数値を渡したことで見つかっています。また、見つけたバグごとに期待する動作の根拠をコードのコメントから引用して判定していたので、判定を確かめる作業は短く済みました。

人の担当として残ったのは、property を書くこと、エージェントの判定を確かめること、gm を直すこと、そして直した後にテストの期待値を仕様に合わせることでした。


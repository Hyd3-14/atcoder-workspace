# AtCoder・科学大院試ワークスペース

Go を通常解答の第一言語とし、既存 C++ 解答を維持しながら、C による科学大情報工学系大学院入試第3問対策を行うワークスペースです。問題ディレクトリを単位に `main.go`、`main.cpp`、`main.c` を置きます。

## 初期セットアップ

WSL2 の Bash 環境を前提とします。

```bash
mise trust
mise install
uv tool install online-judge-tools==11.5.1
```

`online-judge-tools` は mise registry に直接登録せず、既存環境と同じ `uv tool` で導入します。AtCoderへのログインは各ツールの標準手順で行い、Cookieやトークンはリポジトリへ置かないでください。

`mise activate` 済みのシェルでは `scripts/` が `PATH` の先頭に入り、リポジトリ版 `acs` を短い名前で実行できます。未設定なら `./scripts/acs` を使います。

確認：

```bash
mise exec -- go version
mise exec -- acc --version
oj --version
```

## ディレクトリ

```text
contests/   今後作る通常のAtCoderコンテスト
practice/   分野別演習と再挑戦用コピー
exam/       科学大過去問メモ、C演習、生成類題
templates/  Go、C++、C、学習記録の最小テンプレート
scripts/    問題操作CLIと既存の一括取り込み処理
docs/       運用資料と院試向け進捗チェックシート
```

既存の `abc/`、ルート直下の `abc446/`、`01_dp/`〜`06_greedy/` は移動しません。新規分から段階的に上記構造を使います。

## 基本操作

コンテスト全体の取得は従来どおり `acc` に委譲します。

```bash
acs new contest abcXXX
```

個別問題や院試演習を作る場合：

```bash
acs new problem practice/binary-search/example go
acs new problem exam/c-drills/pointer-basic c
acs new problem practice/important-problem go cpp c
```

既存問題へ言語を追加する場合：

```bash
cd contests/abcXXX/a
acs add go
```

問題ディレクトリ内では次を使います。

```bash
acs run go
acs test go
acs fmt go
acs check go
acs finish go
acs submit go
acs url
acs review go
```

実装が1言語だけなら言語引数を省略できます。複数の `main.*` がある場合は誤操作防止のため省略できません。

同じ操作は mise task からも実行できます。

```bash
mise run test -- go
mise run finish -- c
```

## ビルド方針

- Go: リポジトリルートの単一 `go.mod` を使い、提出ファイルは `main.go` だけで完結させます。AtCoder の現行 Go 1.25.1 に合わせています。
- C++: `gnu++23`、警告付き。`run` は Sanitizer 付き、`test` / `check` は `-O2` です。
- C: ローカル GCC との互換性から `c2x`、警告と `-Wconversion` 付き。`run` は AddressSanitizer / UndefinedBehaviorSanitizer、`test` / `check` は `-O2` です。
- C/C++整形: miseで管理する `clang-format` 21.1.8を使い、ルートの `.clang-format` に定義したLLVMベース（4-space、100桁、ポインタ左寄せ）で整形します。

新規 C/C++テンプレート先頭の `//go:build ignore` は、同じ問題ディレクトリに Go 実装を置いたとき、`go test ./...` が C/C++ を cgo source と誤認しないためのものです。GCC/G++では通常のコメントとして扱われます。

[AtCoderの現行実行環境](https://atcoder.jp/contests/practice/rules?lang=ja) は C++23 (GCC 15.2.0)、C23 (GCC 14.2.0)、Go 1.25.1 です。コンテスト固有のルールがある場合はそのページを優先してください。

## テストと提出

`acs test` は問題ディレクトリの `test/` を `oj test` で実行します。サンプルがない場合：

```bash
oj download -d test <問題URL>
```

`acs submit` は必ず同じ言語のサンプルテストを先に実行し、失敗時は終了します。成功した場合だけ `.task-url` または親の `contest.acc.json` からURLを決定し、`oj submit <URL> main.<ext>` を実行します。AtCoderの言語IDは固定しません。

自動提出に失敗した場合は提出先URLを表示して終了します。URLだけ必要なら `acs url` を実行してください。

## 学習記録と院試対策

各問題の `problem.md` は問題メタ情報、`solution.md` は方針・正しさ・計算量・再挑戦日を記録します。進捗インデックスは [科学大 情報工学系向け AtCoder 推奨問題チェックシート](docs/isct-atcoder-checklist.md) に残し、詳細メモは問題ごとに分離します。

Goで頻用する標準入力、slice、sortなどは [Go競プロチートシート](docs/go-cheatsheet.md) にまとめています。

院試問題では [院試解答テンプレート](templates/exam-solution.md) を使い、状態定義、初期条件、遷移、停止条件、正しさ、計算量、改善の種類まで説明します。過去問本文は再配布条件を確認せず複製しません。

## Zed

[`.zed/tasks.json`](.zed/tasks.json) に次の task を用意しています。

- Run current problem
- Test current problem
- Format current file
- Submit current problem

Zed が提供する `$ZED_DIRNAME` を問題ディレクトリ、`$ZED_LANGUAGE` を言語指定として使います。個人の絶対パスやキーバインドは含めていません。

`.zed/settings.json` ではGo、C、C++の保存時formatを有効にしています。Goは`gopls`、C/C++は`clangd`のformatterを使います。`clangd`のC/C++ formatterは`clang-format`と同じ実装で、ルートの`.clang-format`を読み込みます。手動formatは `Ctrl+Shift+I` または `acs fmt <language>` でも実行できます。

## 既存コマンドからの移行

従来のグローバル `acs` は C++ 固定で、テスト成功後にクリップボード・ブラウザ・Git commitまで実行していました。リポジトリ版は副作用を分離し、自動commitを行いません。`mise activate` 後に `whence -v acs` で `scripts/acs` が選ばれていることを確認してください。

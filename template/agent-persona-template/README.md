# agent-persona-template

<!-- バンドルの manifest を兼ね、バンドル全体に効く決まりを書くファイル。どの入口でも最初に読まれる。 -->

## manifest

- 仕様の版：1.0.0
- エージェントの ID：（入口が変わっても同じ名前の ID）
- 各サービスが付けた番号：
  - （サービス名）：（そのサービスが付けた番号）
- 最終更新日：（YYYY-MM-DD HH:MM (UTC±HH:MM)）

| ファイル・ディレクトリ | sha256 |
|---|---|
| README.md | （README.md 自身を除く） |
| IDENTITY.md | a8919f4ecd4ad1dfeede8effd83386850119d4d0cd39643e4af54210915972d4 |
| SOUL.md | 96dfaaea732247152772bd7a74378b15ed87e70c137ca0c997c959b48ca16e86 |
| USER.md | 15d4c6de372da9f08a474f681c3aec6a378fbfe8292659c74ff0c1f3d29b3318 |
| BACKGROUND.md | 281434399c7f9d922a7ac119e23d0e1fca7e4849442148f77acacdaa55803b18 |
| MEMORY.md | f0ed2b19e4d6e34fd3dd78cc45aa9fd0c54c45e0a98f8060165fb5e58abeb341 |
| snapshot/ | 1e599a67151d03f2b92bf27b67c75d54f49d401e2b3753129e2c618ecd4aada9 |
| character_design/ | c88b926b7f350db2113675eb9489d44b75a140c78b46890bf559650c3791d52f |

<!-- manifest の表には、いちばん上の階層のファイルを一つずつ挙げ、snapshot/ と character_design/ はディレクトリごとに一行ずつ挙げる。character_design/ の行は、images/、voices/、character_design/ の直下にあるファイルをすべて含む。README.md 自身の sha256 は載せない。ファイルやディレクトリの中身を変えたら sha256 と最終更新日を更新する。 -->

ディレクトリの sha256 の出し方。

- そのディレクトリの下にある通常のファイルを、下の階層も含めてすべて集める（`.gitkeep` も含める）。
- ファイルごとに `<sha256 hex>  <そのディレクトリから見た相対パス（区切りは /）>` の行を作る。sha256 とパスの間は半角スペース二つ。
- 行を、パスのバイト順（LC_ALL=C）で並べる。
- 行を LF でつなぎ、最後にも LF を付ける。文字コードは UTF-8。
- このテキストの sha256 が、ディレクトリの sha256。
- 通常のファイルが一つもないディレクトリは、空のテキスト（0 バイト）の sha256 `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` になる。

出し方の例（DIR にディレクトリを入れる）。

```sh
(cd DIR && find . -type f -print0 | LC_ALL=C sort -z | while IFS= read -r -d '' f; do printf '%s  %s\n' "$(sha256sum < "$f" | cut -d' ' -f1)" "${f#./}"; done) | sha256sum
```

## 食い違ったときの優先順位

1. 所有者の最新の明示
2. SOUL.md
3. IDENTITY.md
4. README.md：バンドル全体に効く決まりを書く。
5. USER.md：所有者の情報・好み・決まりごと。
6. BACKGROUND.md、MEMORY.md：記録。
7. snapshot/：生データの写し。

character_design/ は順位に入れない。

## 入口ごとの変換

仕様は厳密に書かれている。各入口（サービス）は、バンドルを自分の形に自分で変換する。

## snapshot とコンパクション

snapshot とコンパクションをいつやるかは、バンドルを渡された各サービスの AI（LLM）側が決める。ただし、snapshot の作り方は次の手順に固定する。

snapshot/ には、コンパクション（サマライズ）する前の生データのスナップショットを別に置いておき、必要なら参照できるようにする。生データの写しを置く対象は、BACKGROUND、MEMORY、SOUL、IDENTITY の四つ。

- BACKGROUND_RAW-FROM_YYYYMMDD-TO_YYYYMMDD.md
- MEMORY_RAW-FROM_YYYYMMDD-TO_YYYYMMDD.md
- SOUL_RAW-FROM_YYYYMMDD-TO_YYYYMMDD.md
- IDENTITY_RAW-FROM_YYYYMMDD-TO_YYYYMMDD.md

このほかに、snapshot/ の下に `episodes/` を置いてよい。episodes/ には、コンパクションの対象ではないが、エージェントの振る舞いの見本として残す原文（たとえば、過去のロールプレイの原文と、その一覧を書いた NOTES.md）を、元のファイル名のまま置く。episodes/ の中のファイルは、上の `<NAME>_RAW-FROM_…` の命名と期間の決まりの対象にしない。episodes/ に置いたファイルも、あとから書き換えない。

### snapshot の作り方の手順

1. コンパクションする前に、対象のファイル（BACKGROUND.md、MEMORY.md、SOUL.md、IDENTITY.md）の中身を、そのまま写して snapshot/ に置く。
2. ファイル名は `<NAME>_RAW-FROM_YYYYMMDD-TO_YYYYMMDD.md` とし、`<NAME>` には BACKGROUND、MEMORY、SOUL、IDENTITY のどれかを入れる。FROM にはその期間の始まりの日、TO には終わりの日を、年月日 8 桁で入れる。
3. 同じ `<NAME>` の snapshot どうしで、期間を重ねない。
4. 期間の両端の日は、その期間に含める。そのため、前の snapshot の TO の翌日を、次の snapshot の FROM にする。
5. 写すときは、要約や書き換えをせず、コンパクションする直前の中身を一字一句そのまま写す。
6. 置いた snapshot は、あとから書き換えない。
7. snapshot を置いたら、README.md の sha256（snapshot/ はディレクトリの sha256）と最終更新日を更新する。

サマライズした後の本文は、それぞれの本体のファイル（BACKGROUND.md、MEMORY.md、SOUL.md、IDENTITY.md）にある。snapshot/ はその元になった生データを置く場所。

## character_design

character_design/ には、エージェントの見た目と声を作るための資料を置く。アバター画像の原本（マスタ）は、ここに置く。

images/ に入れるもの。

- 画像生成プロンプト・規則
- アバター画像
- 三面図
- 表情差分
- ここに挙げたものは例で、これに限らない。

voices/ に入れるもの。

- 音声生成プロンプト・規則
- ボイスサンプル
- ここに挙げたものは例で、これに限らない。

IDENTITY.md にはアバター画像のURLを書くので、画像の実体はこちらに置く、という関係になる。

## ファイルの扱い方

- 秘密の値（secrets、個人情報など、一般的なセキュリティインシデントに関わるもの。ここに挙げたものは例で、これに限らない）は、バンドルのどこにも置かない。
- 内容の制限がある入口に対しても、バンドルは一旦すべて渡す。取捨選択は受け取る側が行う。
- ファイルの作成は必須ではない。ただし、ある入口で要らないという理由で、バンドルから要らないファイルを消したりはしない。

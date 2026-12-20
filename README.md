# agent-persona-template

[English](README_EN.md)

agent-persona-template は、一つのエージェントの人格や記憶を、AI サービスや環境をまたいで持ち運び、どの環境でもそのエージェントを戻せるようにするファイルのまとまり（バンドル）のテンプレートです。

目的は、どの AI サービスでも同じ感覚でエージェントとやり取りできるようにすることです。内容の制限（扱える内容の範囲）が AI サービスや環境ごとに違うか、アバターを変えられるかといったサービス固有の違いがあっても、反映できるところは最大限反映します。また、どの AI サービスでも間違えずにバンドルの内容を更新できるようにします。

- 版：1.0.0
- 仕様：[`spec/agent_persona_template_spec.md`](spec/agent_persona_template_spec.md)

## リポジトリの構成

```
.
├── README.md                      このファイル
├── README_EN.md                   英語版の README
├── LICENSE                        MIT ライセンス
├── CONTRIBUTING.md                コントリビューションガイド
├── SECURITY.md                    セキュリティポリシー
├── .gitignore                     Git で管理しないファイルの一覧
├── spec/
│   └── agent_persona_template_spec.md   バンドルの仕様
└── template/
    └── agent-persona-template/    バンドルのテンプレート
```

## テンプレートの構成

`template/agent-persona-template/` の中身は次のとおりです。

| ファイル・フォルダ | 内容 |
|---|---|
| `README.md` | バンドルの manifest を兼ね、バンドル全体に効く決まりを書く。どの AI サービスや環境でも最初に読まれる |
| `IDENTITY.md` | エージェントの外見的な、つまり外に表れる特徴（名前、役割・役職、話し方など） |
| `SOUL.md` | エージェントの内面的な、つまり外に表れない特徴（性格、価値観、行動理念、判断基準、境界線） |
| `USER.md` | 所有者の情報（名前、タイムゾーン、好み、「こうしてほしい」という決まりごと） |
| `BACKGROUND.md` | エージェントの自分史 |
| `MEMORY.md` | 所有者の指示をこなすうえで必要な記録 |
| `snapshot/` | コンパクション（サマライズ）する前の生データの写し |
| `character_design/images/` | 画像生成プロンプト・規則、アバター画像、三面図、表情差分など |
| `character_design/voices/` | 音声生成プロンプト・規則、ボイスサンプルなど |

空のフォルダには `.gitkeep` を置いています。ファイルの作成は必須ではありませんが、ある AI サービスや環境で要らないという理由で、バンドルからファイルを消しません。

## 使い方

1. `template/agent-persona-template/` を、使う場所にコピーします。
2. コピーした各ファイルの `（　）` で囲んだ記入欄と、案内のコメント（`<!-- -->`）に従って、エージェントの内容を書き込みます。
3. `README.md` の manifest に、エージェントの ID、各サービスが付けた番号、最終更新日（`YYYY-MM-DD HH:MM (UTC±HH:MM)` の形）を書き、各ファイルの sha256 を更新します。
4. バンドルを AI サービスや環境に渡します。仕様は厳密に書かれていて、各 AI サービスや環境がバンドルを自分の形に自分で変換します。

各ファイルに何を書き、何を書かないか、manifest の sha256 の出し方、snapshot の作り方は、仕様とテンプレートの `README.md` に書かれています。

## ライセンス

このリポジトリは [MIT ライセンス](LICENSE) のもとで公開します。

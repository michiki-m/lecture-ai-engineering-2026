# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：`glossary_search_glossary`
- STEP 2 の [tool call]：`glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：`fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]：
  `aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})`
  `aws_aws___search_documentation({'search_phrase': 'Using versioning in S3 buckets', 'topics': ['general']})`
- 気づき・疑問：
  - **MCPサーバー経由のツール命名規則と自動接続の仕組み（STEP 1・2）：** `app/mcp_server.py` 側では `search_glossary` として定義されている関数が、`app.mcp_agent` から見るとサーバー名（`glossary`）がプレフィックスとして付与された `glossary_search_glossary` という名前でモデルに公開されることを確認した。また、設定ファイル（`app/mcp_servers.json`）に基づいてエージェント起動時にMCPサーバープロセスが自動で立ち上がり、説明文や引数スキーマまでそのままモデルへ渡される仕組みを理解できた。
  - **ツール説明文（docstring）の指示への忠実さ（STEP 2）：** `glossary_search_glossary` の説明文にある「query には調べたい用語を1つだけ入れる（例: "LoRA"）」という制約に従い、長い質問文から核心のキーワードだけを抜き出して `{'query': '3レベル'}` と適切に呼び出せていることが `--trace` から確認できた。
  - **外部MCPサーバーのプラグアンドプレイ性とツール定義のトークン増（STEP 3）：** `app/mcp_servers.json` に `fetch` の定義を追加するだけで、エージェントの本体コードを一切書き換えることなく `uvx` 経由で外部の公開MCPサーバー（`mcp-server-fetch`）が自動インストール・起動され、モデルに新しい能力（Webページ取得）を追加できることを確認した。また、`fetch_fetch` サーバーが `robots.txt` を確認した上でリダイレクト先（`intro.md`）を自動取得していること、さらにツール定義スキーマが増えた分だけ入力トークン数も増加している（717 → 2,230 tokens）ことが分かった。
  - **リモートMCPサーバー接続と英語クエリへの自律的な言い換え（STEP 4）：** `aws` はローカルでプロセスを起動するのではなく、リモートURL（`https://knowledge-mcp.global.api.aws`）へ直接接続して5つのツール（合計7ツール）を利用可能にしていた。ツール数と長大な説明文が増えたことで入力トークン数はさらに増加（11,153 tokens）した。また、`--trace` を見ると、最初は日本語（`'Amazon S3 バージョニング 概要'`）で検索して期待した概要ページが取れなかったため、モデルが自ら英語クエリ（`'Using versioning in S3 buckets'`）に言い換えて再検索し、正確な公式ドキュメント（`What is Amazon S3?` の `### S3 Versioning`）にたどり着いている点も興味深い。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：

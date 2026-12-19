# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-160ef676cc63f04a133052142e"
- STEP 4 の `cloudfront_distribution_id`：EHKW9LKKHTXCJ
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T06:43:42.715000+00:00 2026/12/06/[$LATEST]700d7e426a1e479c9f93f4039435da26 Using model: us.amazon.nova-lite-v1:0
2026-12-06T06:43:47.660000+00:00 2026/12/06/[$LATEST]700d7e426a1e479c9f93f4039435da26 Bedrock response: {"output": {"message": {"content": [{"text": "LoRA（Low-Rank Adaptation）は、大規模な言語モデルのパラメータを効率的に調整するための技術です。この方法は、パラメータの更新を低ランク近似によって 行うことにより、計算効率とメモリ効率を向上させることを目的としています。\n\n主な特徴は以下の通りです：\n\n1. **低ランク近似**: モデルの重み行列を低 ランク近似によって近似することで、必要なパラメータの数を大幅に削減します。これにより、モデルのサイズを小さく保ちながら、高性能を維持することができます。\n\n2. **効率的な更新**: 低ランク近似を通じて、モデルの調整や微調整を行う際の計算コストとメモリ使用量を大幅に削減できます。これにより、大規模な モデルの転移学習や微調整をより効率的に行うことができます。\n\n3. **適応性**: LoRAは、既存の言語モデルに適応させることができ、既存のインフラストラク チャやモデルを流用しながら、性能を向上させることができます。\n\nLoRAは、特に大規模な言語モデルを扱う際に有効で、研究や実用的な応用において広く利用されています。例えば、特定のタスクにモデルを適応させる際に、計算資源を節約しながら高性能を得ることができます。\n\nこの技術は、自然言語処理の分野で活発に研究・応用されており、今後さらに発展していくことが期待されています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 3, "outputTokens": 346, "totalTokens": 349, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T06:43:47.673000+00:00 2026/12/06/[$LATEST]700d7e426a1e479c9f93f4039435da26 REPORT RequestId: 6447cb30-c016-4e18-9349-2722c8f48af1    Duration: 6644.24 ms        Billed Duration: 6973 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 328.72 ms
```

- 気づき・疑問：
  - **共有ロールへの自動フォールバック**：STEP 1 の単体確認では `ThrottlingException`（`Too many tokens per day`）が発生したものの、アプリ実行時は Lambda 側で共有 Bedrock ロールへ自動的に切り替わり、問題なく回答が返る仕組みを実感できた。
  - **IaC と認証境界の設計**：`terraform plan` でリソースや IAM 権限を事前確認してから適用できる安心感や、ログイン前の API アクセスが Lambda に到達する前に API Gateway と Cognito によって `401` で遮断される流れを理解できた。
  - **疑問**：実運用において、このようなロール切り替え（フォールバック）や認証エラーの発生状況は、CloudWatch Logs やメトリクスでどのように監視・アラート設計するのが一般的か気になった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎

- やったこと：
  - STEP 1〜5 の手順でチャットアプリ（simplechat）の初回デプロイを完了し、公開 URL（CloudFront）からのログイン、パスワード変更、チャット応答、未ログイン時の 401 エラー、および CloudWatch Logs での実行ログ確認を行った。
  - 同一スレッドで 5 回連続して質問する会話テストを追加で行い、履歴の累積による入力トークンの増加挙動を確認した。
  - `terraform state list` で作成された全 36 リソースと役割の対応を確認し、5 往復分の実測トークン数をもとに Amazon Nova Lite の推論月額費用を試算した。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**：
    - 実行時刻：`2026-12-06T06:43:47.660000+00:00`
    - 使用モデル：`us.amazon.nova-lite-v1:0`（自アカウントのトークンが利用不可だったため、Lambda 側で運営の共有 Bedrock ロールへ自動切替して応答）
    - トークン数：入力 `3` tokens / 出力 `346` tokens（合計 `349` tokens）
    - 実行時間：Lambda 実行時間 `6644.24 ms`（うち初回コールドスタート `Init Duration: 328.72 ms`、メモリ使用量 `92 MB`）
  - **公開範囲**：
    - 画面の URL（CloudFront）：インターネット上に公開されており誰でもアクセス・ログイン画面の表示が可能だが、`terraform.tfvars` の `allowed_emails` に登録されたメールアドレスのユーザー以外はログインできない。
    - サインアップ：Cognito の設定および画面仕様により、新規アカウント作成（サインアップ）は無効化されており、事前登録されたユーザー以外はアカウントを作れない。
    - API（API Gateway）：Cognito Authorizer による認証が必須となっており、未ログイン状態（有効な認証トークンなし）でリクエストを送ると Lambda は起動せず `401 Unauthorized` で遮断される。
  - **構成**（`terraform state list` による各役割と作成リソースの対応）：
    - 画面の配信（CDN）：`aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`
    - 画面ファイルの保存：`aws_s3_bucket.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend[...]`
    - 利用者の認証：`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`
    - API の入口：`aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post`（および CORS 用 `options`）、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod`、`aws_api_gateway_gateway_response.cors[...]`
    - アプリの処理：`aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic`
    - 回答の生成：`aws_iam_role_policy.chat_lambda_bedrock`
    - ログ：`aws_cloudwatch_log_group.chat_lambda`
  - **月額試算**：
    - **利用量の前提（会話継続によるトークン増加を考慮）**：
      - 1人が1つのスレッドで **5回連続して質問する（5往復＝1会話セット）** と仮定する。
      - 利用者 100 人 × 1 日 2 セット（質問 10 回分） × 20 営業日 = **月間 4,000 会話セット（総質問数 20,000 回）**。
    - **1 会話セット（計 5 回の質問）あたりの累積トークン数**（STEP 5 のログ実測値）：
      - 会話を続けると過去のやり取りが毎回入力に含まれるため、1 回目から 5 回目にかけて入力トークン数が累積的に増加する。
        - 1 回目：入力 `3` tokens / 出力 `346` tokens（計 `349` tokens）
        - 2 回目：入力 `355` tokens / 出力 `336` tokens（計 `691` tokens）
        - 3 回目：入力 `702` tokens / 出力 `489` tokens（計 `1,191` tokens）
        - 4 回目：入力 `1,209` tokens / 出力 `512` tokens（計 `1,721` tokens）
        - 5 回目：入力 `1,744` tokens / 出力 `512` tokens（計 `2,256` tokens）
      - **1 会話セット（5 回分）の合計**：入力 **`4,013` tokens** / 出力 **`2,195` tokens**（1 質問あたり平均：入力 `802.6` tokens / 出力 `439.0` tokens）
    - **モデル単価**（[Amazon Bedrock の料金ページ](https://aws.amazon.com/bedrock/pricing/) / US East バージニア北部 / `Amazon Nova Lite`）：
      - 入力単価：$0.00006 / 1,000 tokens（$0.06 / 100万 tokens）
      - 出力単価：$0.00024 / 1,000 tokens（$0.24 / 100万 tokens）
    - **推論の月額**：
      - 1 会話セット（5 回分）あたりの推論コスト = (`4,013` × $0.00006 / 1,000) + (`2,195` × $0.00024 / 1,000) = $0.00024078 + $0.0005268 = **約 $0.000768 / セット**
      - 月間推論コスト（4,000 セット ＝ 20,000 質問） = 4,000 × $0.00076758 = **約 $3.07 / 月（1 ドル 150 円換算で約 461 円）**
      - ※1 回目単発（入力 `3` / 出力 `346` tokens）のみで 20,000 回計算した場合の約 $1.66 と比べ、会話履歴の累積により入力トークンが約 267 倍（平均 802.6 tokens）に増えることで、月額コストは約 1.85 倍になる。
      - ※上記は Bedrock の推論料金（無料枠なし）のみであり、実際には Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の利用料金も利用量に応じて発生する（Lambda の月 100 万リクエスト常時無料枠や、新規アカウント 12 か月間の無料枠条件に照らし合わせると、月 2 万回規模の検証利用であれば周辺インフラの課金はほぼ無料枠内に収まると考えられる）。

- AI ツールを使った箇所と、自分で確かめた範囲：
  - **AI ツールを使った箇所**：`terraform state list` の各リソースの内容理解など。
  - **自分で確かめた範囲**：AWS SSO ログイン、`terraform plan` / `apply` のリソース・権限確認、`terraform state list` の実行、ブラウザでのログインと 5 往復の連続チャットテスト、`curl` による 401 認証エラー確認など。

- 気づき・疑問：
  - **会話履歴の累積による入力トークンの急増**：過去の講義回で「会話を続けると履歴も毎回入力に含まれてトークンが膨らむ」と学んでいたが、今回同一スレッドで 5 回連続して質問した結果、実際に入力トークン数が 1 回目の `3` tokens から 5 回目の `1,744` tokens まで累積的に増え、月間コスト試算も単発前提（約 $1.66）の約 1.85 倍（約 $3.07）になることを実測値で裏付けられた。実運用では会話の継続を前提とした見積もりが不可欠だと改めて実感した。
  - **コールドスタートの影響と `maxTokens` 制御**：初回の Lambda 実行（`6644.24 ms` / `Init Duration: 328.72 ms`）に対し、2 回目以降のウォーム状態では `2.3〜3.7 秒` 台へ短縮されること、また出力トークンが `512`（`stopReason: "max_tokens"`）で打ち切られる挙動を実測ログから確認できた。
  - **無料利用枠の切り分け設計**：Bedrock の推論課金（常設無料枠なし）と周辺インフラ（Lambda の常時無料枠や 12 か月限定枠）では料金体系が異なるため、まず無料枠なしの定価ベースで積み上げたうえで条件を照合する試算手順の重要性を理解した。
  - **疑問**：会話履歴が長くなった際のコスト増大やコンテキスト上限を防ぐため、実務では「過去 N 往復分だけを送信する（スライディングウィンドウ）」のか、「古い履歴を LLM で要約して圧縮する」のか、またその制御はフロントエンド側（`conversationHistory`）と Lambda 側のどちらに持たせるのが一般的か気になった。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-XXXXXXXXXXXX-us-east-1 を削除しました。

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

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：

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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：

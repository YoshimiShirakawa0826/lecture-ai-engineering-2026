# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E8ZJHFRF24FVE`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
Using model: us.amazon.nova-lite-v1:0
Bedrock response: {"output":{"message":{"content":[{"text":"AIエンジニアリングは、人工知能（AI）技術を開発、設計、実装、および維持するためのプロセスと方法の集合体です。..."}],"role":"assistant"}},"stopReason":"max_tokens","usage":{"inputTokens":9,"outputTokens":512,"totalTokens":521,"cacheReadInputTokenCount":0,"cacheWriteInputTokenCount":0}}
REPORT RequestId: 5c6cb898-9863-4f60-beff-0e66bae4cc54 Duration: 5434.50 ms Billed Duration: 5784 ms Memory Size: 128 MB Max Memory Used: 91 MB Init Duration: 349.27 ms
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：Terraformで初期化・計画・適用を行い、CloudFront経由の画面、Cognitoログイン、API認証、LambdaとBedrockの応答を確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：観測時刻は2026-12-21 01:57 UTC。モデルは `us.amazon.nova-lite-v1:0`、ログの使用量は入力9トークン・出力512トークン・合計521トークン。Lambdaは `Duration: 5434.50 ms`、メモリ使用量は91 MBだった。
  - 公開範囲：画面の配信先は誰でもブラウザで開けるが、チャット画面からのサインアップは無効で、Cognitoに登録された許可済みメールアドレスだけがログインできる。チャットAPIはログイン時に取得したCognitoトークンが必要で、ログインせずに呼ぶとAPI Gatewayから `401 Unauthorized` を返される。
  - 構成：画面配信は `aws_cloudfront_distribution` と `aws_s3_bucket`、認証は `aws_cognito_user_pool`・`aws_cognito_user`・`aws_cognito_user_pool_client`、API入口は `aws_api_gateway_rest_api`・`aws_api_gateway_authorizer`・`aws_api_gateway_stage`、処理は `aws_lambda_function.chat`、回答生成はAmazon Bedrock、ログは `aws_cloudwatch_log_group.chat_lambda`。IAMロール・ポリシー、API Gatewayのメソッド／統合／デプロイ、CloudFrontの配信設定などもTerraformで管理している。state用の別S3バケットはTerraform stateを保存するために演習とは別に作成した。
  - 月額試算：利用者100人×1日10回×20日＝月20,000質問を仮定する。1回答あたり入力9トークン、出力512トークン、Amazon Nova Liteのオンデマンド料金を入力$0.06／1Mトークン、出力$0.24／1Mトークンとして計算した。推論月額は `20,000 × (9 × $0.06/1M + 512 × $0.24/1M) = $2.47/月`。これは短い単一の観測呼び出しと同じトークン数で一定だと仮定した概算で、会話履歴が増える入力トークンや無料利用枠、Lambda・API Gateway・CloudFront・S3・CloudWatch Logsの料金は含まない。
- AI ツールを使った箇所と、自分で確かめた範囲：AIツールでTerraformコマンドの実行と結果の整理を依頼し、計画の要約、apply結果、401、LambdaのログをAWSの出力で確認した。月額単価はAmazon Bedrockの料金ページで確認し、トークン数は実際のLambdaログの `usage` を使用した。
- 気づき・疑問：ターミナルを使ってチャットボットを作り、その費用についても実践で確認できたのが良かった。ターミナルでうまくいかない時はAIエージェントに相談しながら行うことで宿題を提出できた。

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
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット <BUCKET> を削除しました。`

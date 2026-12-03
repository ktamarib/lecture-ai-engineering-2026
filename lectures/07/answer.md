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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`："EHURMQQXM7OKV"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-03T00:54:30.222000+00:00 2026/12/03/[$LATEST]a333f36bbeb74096b167f9976f88c752 Using model: us.amazon.nova-lite-v1:0
2026-12-03T00:54:35.462000+00:00 2026/12/03/[$LATEST]a333f36bbeb74096b167f9976f88c752 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできますか？質問や話したいことがありましたら、どうぞお知らせください。元気に過ごしていますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 34, "totalTokens": 36, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-03T00:54:35.481000+00:00 2026/12/03/[$LATEST]a333f36bbeb74096b167f9976f88c752 REPORT RequestId: 53b7dde9-612f-4dcc-9c00-4c56e2a7f7c4    Duration: 7688.86 ms    Billed Duration: 8097 ms        Memory Size: 128 MB      Max Memory Used: 92 MB  Init Duration: 407.55 ms
```

- 気づき・疑問：クラウドサービスを使うことでかなり省力化して認証などの構築が行えることを確認した。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：演習の STEP 3〜5 を完了し、plan・apply・ログイン前の API アクセス・Lambda のログを確認した。基礎として、動作、公開範囲、構成、推論の月額試算を記録した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

  - 動作：2026-12-03T00:54:30.222Z 付近の Lambda ログで、モデル `us.amazon.nova-lite-v1:0` を使用し、応答が返ったことを確認した。1 回の利用は入力 2 トークン、出力 34 トークンで、実行時間は `7688.86 ms`、メモリ使用量は 92 MB、課金時間は `8097 ms`だった。
  - 公開範囲：画面の URL 自体はブラウザから開けるが、`allowed_emails` に登録された利用者以外はサインアップ・ログインできず、ログインしない API 呼び出しは HTTP 401 になる。認証前に Lambda は呼ばれないため、画面からも API からも認証済み利用者以外は利用できない。
  - 構成：画面配信は CloudFront、画面ファイルは S3、認証は Cognito、API の入口は API Gateway、処理は Lambda、回答生成は Bedrock、ログは CloudWatch Logsを使う構成になっている。Terraform の state に含まれる主なリソースは次のとおり。

```text
aws_iam_role_policy.chat_lambda_bedrock
aws_iam_role_policy_attachment.chat_lambda_basic
aws_lambda_function.chat
aws_lambda_permission.api_gateway
aws_s3_bucket.website
aws_s3_bucket_cors_configuration.website
aws_s3_bucket_policy.website
aws_s3_bucket_public_access_block.website
aws_s3_object.config_js
aws_s3_object.frontend["assets/index-CcxwEGk7.css"]
aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]
aws_s3_object.index_html
```

  - 月額試算：利用者 100 人が1日10回、20日利用すると、1か月の質問数は `100 × 10 × 20 = 20,000` 回と仮定した。1回あたりのログ値は入力 2 トークン、出力 34 トークンとした。Amazon Nova Lite のリージョン内オンデマンド推論単価を公式料金ページで入力 $0.06 / 1M トークン、出力 $0.24 / 1M トークンと確認した前提で計算すると、推論の月額は `20,000 × (2 × $0.06 / 1,000,000 + 34 × $0.24 / 1,000,000) ≒ $0.17` になる。

- AI ツールを使った箇所と、自分で確定した範囲：基礎欄の文章整形と月額計算式の整理、実装欄の記録整理に AI を使った。実装の変更箇所は自分で特定し、`terraform plan` の差分、apply の結果、Lambda のログ・トークン数・実行時間を自分で確認した。
- 気づき・疑問：短い1回の推論だけでは月額は約 $0.17 だが、会話履歴を含む入力トークン数や利用回数が増えると料金が変わる。認証は API Gateway と Cognitoで事前に行われるため、認証失敗時には Lambda のログや課金が発生しない点を確認できた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`simplechat/lambda/index.py` の Nova Lite の生成設定で、`inferenceConfig.maxTokens` を 512 から 128 に変更した。返答の最大長と出推論コストを抑える効果を確認するためで、変更したファイルはこの 1か所だけにした。
- plan の差分（最後の行と、変わるリソース）：

```text
Terraform used the selected providers to generate the following execution
plan. Resource actions are indicated with the following symbols:
  ~ update in-place

  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
      ~ last_modified                  = "2026-12-03T00:47:11.556+0000" -> (known after apply)
      ~ source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM=" -> "zfhPkzb29ii0QVMwnxWA9SdK724P7/P8LrQeS4nehzY="
        tags                           = {}
        # (30 unchanged attributes hidden)

        # (4 unchanged blocks hidden)
    }

Plan: 0 to add, 1 to change, 0 to destroy.
```

- 変更の前後の結果（同じ質問での違い）：同じ質問 `Hello` を `maxTokens=128` の実装版と、元の `maxTokens=512` の版でそれぞれ Lambda を直接実行した。
  - 実装版（128）：応答本文は約 77 トークンで、`stopReason` は `end_turn`だった。入力 1 トークン、出力 77 トークン、実行時間 5231.21 ms、メモリ使用量 92 MB。
  - 元の版（512）：応答本文は約 50 トークンで、こちらも `stopReason` は `end_turn`だった。入力 1 トークン、出力 50 トークン、実行時間 4431.74 ms、メモリ使用量 92 MB。
  - 上限値を下げたことで明確に途中打ち切りになったわけではなく、どちらもモデルが自然に応答を終えていた。また、今回の応答は生成のばらつきがあるため、50 トークンと 77 トークンの差だけで最大トークン数の効果を一般化できないと確認した。
- 戻し方と、戻した結果：`index.py` の `maxTokens` を 512 に戻し、`terraform plan -out=day7-revert.tfplan` と `terraform apply day7-revert.tfplan` を実行した。戻した plan は `aws_lambda_function.chat` のみが更新され、`Plan: 0 to add, 1 to change, 0 to destroy.`、`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`だった。元のソースコードハッシュに戻り、保存していた実装版と同じ `Hello` の結果が元の設定で返ったことを確認した。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。

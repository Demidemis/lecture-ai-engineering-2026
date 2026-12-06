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
- STEP 4 の `cloudfront_distribution_id`：E2V3U26ZKXR4CW
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T19:33:16.993000+00:00 2026/12/06/[$LATEST]4a3d2117b1214be3a5b8acc0d4cbfe0b Using model: us.amazon.nova-lite-v1:0
2026-12-06T19:33:20.010000+00:00 2026/12/06/[$LATEST]4a3d2117b1214be3a5b8acc0d4cbfe0b Bedrock response: {"output": {"message": {"content": [{"text": "こんばんは！今日はどのようなことをお手伝いできるでしょうか？何か質問や話したいことがあれば、ぜひ教えてください。楽しい時間を過ごしましょう！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 40, "totalTokens": 46, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T19:33:20.013000+00:00 2026/12/06/[$LATEST]4a3d2117b1214be3a5b8acc0d4cbfe0b REPORT RequestId: 894d2fb8-57b8-4abb-8941-811ac77b61c4    Duration: 4779.81 ms    Billed Duration: 5119 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 338.52 ms
```

- 気づき・疑問：実際にAWSの環境を作る際にはtfvarsなどの設定ファイルを一からどこまで書く必要があるのか。テンプレートのようなものを使いまわせるのだろうか。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：初回デプロイを完了し、動作を確かめました。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 時刻：2026-12-06T19:33:16.993000+00:00 2026/12/06/
  - モデル：us.amazon.nova-lite-v1:0
  - トークン数："inputTokens": 6, "outputTokens": 40, "totalTokens": 46, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0
  - 実行時間：4779.81 ms
  - 公開範囲：画面の URL と API は一般公開されているが、チャットを使えるのは allowed_emails に登録されたメールアドレスのみ。登録されたメールアドレスでログインしないと画面ではチャットできず、API も 401を返す。
  - 構成：
     - 画面の配信（CDN）	aws_cloudfront_distribution.website
     - 画面ファイルの保存	aws_s3_bucket.website, aws_s3_object
     - 利用者の認証	aws_cognito_user.allowed[0], aws_cognito_user_pool.chatbot, aws_cognito_user_pool_client.chatbot
     - API の入口	aws_api_gateway
     - アプリの処理	aws_lambda_function.chat
     - ログ	 aws_cloudwatch_log_group.chat_lambda
  - 月額試算：仮定 利用者 100 人 × 1 日 5 回 × 20 日 = 10,000 回
  
  10,000×(in6×USD 0.36/1M+out40×USD 3.01/1M)=(2.16+120.4)/100=USD 1.2256=JPY 196.096 (USD 1=JPY 160)

- AI ツールを使った箇所と、自分で確かめた範囲：ログの和訳(時間関連)、terraform state listの項目の解説はAIを使用しました。そのほかは自力で確かめました。
- 気づき・疑問：terraform state list の一覧では一つの要素(例えばs3など)に関わるものが複数項目羅列されており、難しかった。


## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate--us-east-1 を削除しました。

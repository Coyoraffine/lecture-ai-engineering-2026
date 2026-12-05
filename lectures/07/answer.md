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
- STEP 4 の `cloudfront_distribution_id`：`E18PUF7OJ8SB0U`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T08:57:45.791000+00:00 2026/12/05/[$LATEST]3d556f46ff3f4d32abdc39b5793b51e7 Using model: us.amazon.nova-lite-v1:0
2026-12-05T08:57:47.384000+00:00 2026/12/05/[$LATEST]3d556f46ff3f4d32abdc39b5793b51e7 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！私はオープンソースの言語モデルに基づいたAIアシスタントです。特定の個人やキャラクターではありませんが、様々な情報を理解し、質問に答えたり、会話をしたり、お手伝いをするよう設計されています。\n\n私には以下のようなことができます：\n\n1. **質問への回答**：幅広いトピックに関する質問に答えることができます。\n2. **情報提供**：歴史、科学、技術、文化など多岐にわたる分野の知識を提供します。\n3. **会話**：日常的な会話や特定のトピックについてのディスカッションを楽しむことができます。\n4. **アドバイス**：一般的なアドバイスやヒントを提供しますが、専門的な助言については適切な専門家に相談することをお勧めします。\n\n何か質問や話したいことがありましたら、どうぞお気軽に聞いてください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 194, "totalTokens": 200, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T08:57:47.392000+00:00 2026/12/05/[$LATEST]3d556f46ff3f4d32abdc39b5793b51e7 REPORT RequestId: 4ab41dc7-92e1-485b-a1aa-638dc07593fb	Duration: 3429.30 ms	Billed Duration: 3786 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 356.50 ms
```

- 気づき・疑問：
  - plan の 36個のうち、17個が API Gateway だった。Lambda は関数と呼び出しの許可の 2個で、入口の定義のほうがずっと多い。
  - STEP 1 の Bedrock の確認は、自分のアカウントでそのまま回答が返った。Lambda のログにも `Switching to the shared Bedrock role` の行は出ておらず、共有の Bedrock には切り替わっていない。
  - `aws configure sso` は一度失敗した。アクセスポータルの初回ログインに時間がかかり、その間にコードの期限が切れて `InvalidGrantException` で終了した。ログインを済ませてからやり直すと通った。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習の STEP 1〜5 でデプロイし、画面から質問を 1つ送った。そのログ、公開範囲、構成を確かめ、推論の月額を試算した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-05 08:57:45（UTC）の質問のログを見た。モデルは `us.amazon.nova-lite-v1:0`。トークン数は入力 6、出力 194、合計 200。Lambda の実行時間は 3,429 ms（課金は 3,786 ms）、メモリは 128 MB のうち 90 MB を使った。
  - 公開範囲：
    - 画面の URL は誰でも開けるが、出るのはログイン画面まで。ログインしないと質問を送れない。
    - API は、ログインせずに呼ぶと 401 が返る（上の `curl`）。
    - サインアップはできない。画面に Create Account のタブがなく、ログインできるのは `allowed_emails` に書いた 1つのアドレスだけ。
  - 構成（`terraform state list` で確かめた）：

    | 役割 | リソース |
    |---|---|
    | 画面の配信 | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
    | 画面ファイルの保存 | `aws_s3_bucket.website` とその設定 3個、`aws_s3_object` 4個 |
    | 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed` |
    | API の入口 | `aws_api_gateway_rest_api.chatbot` など 17個（`aws_api_gateway_authorizer.cognito` が Cognito のトークンを確かめる） |
    | アプリの処理 | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway` |
    | 回答の生成 | Bedrock はリソースとしては作られない。`aws_iam_role_policy.chat_lambda_bedrock` で呼び出す権限を、Lambda の環境変数 `MODEL_ID` でモデルを決めている |
    | ログ | `aws_cloudwatch_log_group.chat_lambda` |

  - 月額試算：推論は月に約 0.94 USD。
    - 質問数：利用者 100人 × 1日 10回 × 20日 = 20,000回。
    - 1回のトークン数：入力 6、出力 194（今回の 1問の実測）。
    - 単価：Amazon Nova Lite は入力 100万トークンあたり 0.06 USD、出力 100万トークンあたり 0.24 USD（Amazon Bedrock の料金ページ、2026-12-05 に確認）。
    - 計算：20,000 ×（6 × 0.06 ＋ 194 × 0.24）÷ 1,000,000 = 0.9384 USD。
    - 含めていないもの：Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金。会話を続けたときに増える入力トークン。
- AI ツールを使った箇所と、自分で確かめた範囲：コマンドの実行と、この記録の下書きに AI ツール（Claude Code）を使った。AWS へのログイン、画面でのログインと質問の送信は自分で行った。plan の内容（36個の作成のみ、Lambda の権限）は、apply の前に自分で読んで確かめた。
- 気づき・疑問：
  - 試算の 99% は出力トークンの分だった（46.56 ÷ 46.92）。入力は 6 トークンしかない。費用を抑えるなら、まず出力の長さ（`maxTokens`）を見ることになる。
  - 今回の質問は 1往復だけなので、入力が極端に少ない。会話が続くと履歴が毎回入力に入るので、実際の利用では入力の割合がもっと大きくなるはず。
  - 疑問：Lambda の課金時間は 3.8秒で、ほとんどが Bedrock の応答待ちだと思う。利用が増えたとき、推論と Lambda のどちらの料金が先に効いてくるのか。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`

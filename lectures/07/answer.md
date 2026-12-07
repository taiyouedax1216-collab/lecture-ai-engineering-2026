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
- STEP 4 の `cloudfront_distribution_id`："E2ERMHA975JAT"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
$ curl -i -X POST "$(terraform output -raw chat_api_endpoint)" \
  -H 'Content-Type: application/json' \
  -d '{"message":"hello","conversationHistory":[]}'
HTTP/2 401 
content-type: application/json
content-length: 26
date: Mon, 07 Dec 2026 03:19:07 GMT
x-amz-apigw-id: H_rS3HqMIAMEqdw=
x-amzn-requestid: 54c7f5d8-bdbc-4260-8bab-f34a9746a483
access-control-allow-origin: *
access-control-allow-headers: Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token
x-amzn-errortype: UnauthorizedException
x-cache: Error from cloudfront
via: 1.1 a1b8552c59d463adda82976d2fee7e6c.cloudfront.net (CloudFront)
x-amz-cf-pop: SIN2-P5
x-amz-cf-id: qBxAuZqvpz2I02QRhjyV-L7jorldDc4RznBYiVdkXeVjRHEJbGIWBQ==

{"message":"Unauthorized"}(aie2026-exercises)
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
$ aws logs tail "/aws/lambda                   aws logs tail "/aws/lambda/$(terraform output -raw chat_lambda_function_name)" --since 10m \
  --filter-pattern '?"Using model" ?"Bedrock response" ?REPORT'
2026-12-07T03:22:08.376000+00:00 2026/12/07/[$LATEST]02500d6901ae4febb910675bea4812ae Using model: us.amazon.nova-lite-v1:0
2026-12-07T03:22:09.220000+00:00 2026/12/07/[$LATEST]02500d6901ae4febb910675bea4812ae Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどのようなお手伝いが必要ですか？質問や話したいことがありましたら、遠慮なくお知らせください。元気に過ごしていますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 35, "totalTokens": 37, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T03:22:09.237000+00:00 2026/12/07/[$LATEST]02500d6901ae4febb910675bea4812ae REPORT RequestId: 11be3232-8ee0-4dd9-bec1-c44f12c4cf69 Duration: 2596.66 ms     Billed Duration: 2924 ms        Memory Size: 128 MB    Max Memory Used: 90 MB  Init Duration: 327.25 ms

```text

```

- 気づき・疑問：Terraformを使うことで、AWS上の複数のリソースをコードからまとめて作成できることが分かった。また、planで事前に変更内容を確認し、applyで実際に反映する流れを理解できた。ログイン前のAPIでは401エラーが返された一方、認証後はLambdaからBedrockを呼び出して回答を生成できており、認証や各サービスの連携の仕組みが興味深かった。36個のリソースがどのように連携して動いているのか、さらに理解を深めたい。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：初回デプロイを完了し、動作を確かめた。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

動作→2026年12月7日03:22（UTC）に、LambdaからAmazon Nova Liteを呼び出し、日本語の回答が生成されたことを確認した。入力2トークン、出力35トークン、合計37トークンで、Lambdaの実行時間は約2.60秒だった。
公開範囲→ログイン前のテストでHTTP/2 401と返ってきてきており、認証なしで利用しようとすると拒否された。一方でログインし、こんにちはと送信したら問題なく利用できたのでメールアドレスとパスワードを知る私のみに限定されている。
構成→terraform state listで各リソースを確認した。CloudFrontとS3がWeb画面の配信、Cognitoがユーザー認証、API GatewayがAPIの受付と認証、Lambdaがチャット処理とBedrockの呼び出し、CloudWatch Logsが実行ログの記録を担当している。また、IAMでLambdaの実行権限を管理していることが分かった。

月額試算→講座受講者1,000人が1日10回、月20日利用すると仮定し、月200,000回の質問を想定した。使用モデルはAmazon Nova Lite（us-east-1）で、AWS公式技術記事を参考に、入力100万トークンあたり$0.06、出力100万トークンあたり$0.24として計算した。

  STEP 5のログでは、1回あたり入力2トークン、出力35トークンだったため、月額推論費用は$1.704となった。ただし、短いテスト入力であり、実際の利用量としては少ないと考えられる。

  そこで、会話履歴などを考慮し、1回あたり入力1,000トークン、出力300トークンと仮定して再計算した。

  - 入力費用：200,000 × 1,000 × $0.06 ÷ 1,000,000 = $12.00
  - 出力費用：200,000 × 300 × $0.24 ÷ 1,000,000 = $14.40
  - **推論費用の月額合計：$26.40**

  これは無料利用枠適用前の推論費用のみの試算であり、Lambda、API Gateway、CloudFront、S3、CloudWatch Logsなどの料金は含まない。また、入力・出力トークン数は仮定値であるため、実際の利用状況によって費用は変動する。

  参考：[AWS公式 Amazon Bedrock料金ページ](https://aws.amazon.com/bedrock/pricing/)

- AI ツールを使った箇所と、自分で確かめた範囲：
ChatGPTを利用してTerraformのエラーの原因やAWSリソースの役割を理解し、月額試算の計算方法や回答の整理を行った。自分ではterraform planとapplyの結果、ログイン前後の動作、Lambdaのログ、terraform state listによるリソース構成を確認した。料金はAWS公式の資料を参考にしたが、実際の請求額は確認していない。
- 気づき・疑問：
Terraformを利用すると、多数のAWSリソースをまとめて構築・管理できることが分かった。また、APIの認証、Lambdaでの処理、Bedrockによる回答生成がそれぞれ異なるサービスで実現されている点が印象的だった。月額試算では、短いテスト入力と実際の利用を想定した場合で費用が大きく変わることが分かった。今後は会話履歴の増加によるトークン数や費用への影響についても調べたい。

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

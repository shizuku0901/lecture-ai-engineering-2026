# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：



```text
Plan: 36 to add, 0 to change, 0 to destroy.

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

- STEP 4 の apply の最後の行：
- STEP 4 の `cloudfront_distribution_id`：
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
website_bucket_name = "simplechat-web-e501e10ca845e95db016c200a4"

cloudfront_distribution_id = "EBZ0JYDIR468Z"

HTTP/2 401

2026-12-03T01:05:52.805000+00:00 2026/12/03/[$LATEST]bccd195d422a4ea08854c00a98371633 Using model: us.amazon.nova-lite-v1:0
2026-12-03T01:05:53.931000+00:00 2026/12/03/[$LATEST]bccd195d422a4ea08854c00a98371633 Bedrock response: {"output": {"message": {"content": [{"text": "Hello! How can I assist you today? If you have any questions or need information on a particular topic, feel free to ask. Whether it's about science, technology, history, or something else, I'm here to help. If you're looking for recommendations, such as books, movies, or places to visit, just let me know!"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 1, "outputTokens": 74, "totalTokens": 75, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-03T01:05:53.946000+00:00 2026/12/03/[$LATEST]bccd195d422a4ea08854c00a98371633 REPORT RequestId: 62552314-1797-48ac-943a-cd279ac24af7    Duration: 2827.43 ms      Billed Duration: 3184 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 356.27 ms

```

- 気づき・疑問：
Helloだと1トークンしか使われないのが意外だった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：<br>
動作：<br>
時間(GMT+0:00)＝入力：12/03 1:05:52 出力：12/03 1:05:53<br>
使ったモデル：us.amazon.nova-lite-v1:0<br>
トークン数：inputTokens:1 + outputTokens:74 = TotalTokens:75<br>
実行時間：2827.43 ms<br>
公開範囲：自分が持っているメールアドレスからしかアクセスできない<br>
構成:<br>
```bash
data.archive_file.chat_lambda
data.aws_caller_identity.current
data.aws_cloudfront_cache_policy.caching_optimized
data.aws_cloudfront_response_headers_policy.security_headers
data.aws_iam_policy_document.chat_lambda_bedrock
data.aws_iam_policy_document.lambda_assume_role
data.aws_iam_policy_document.website_bucket
data.aws_region.current
aws_api_gateway_authorizer.cognito
aws_api_gateway_deployment.chatbot
aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]
aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]
aws_api_gateway_integration.chat_post
aws_api_gateway_integration.options["chat"]
aws_api_gateway_integration.options["root"]
aws_api_gateway_integration_response.options["chat"]
aws_api_gateway_integration_response.options["root"]
aws_api_gateway_method.chat_post
aws_api_gateway_method.options["chat"]
aws_api_gateway_method.options["root"]
aws_api_gateway_method_response.options["chat"]
aws_api_gateway_method_response.options["root"]
aws_api_gateway_resource.chat
aws_api_gateway_rest_api.chatbot
aws_api_gateway_stage.prod
aws_cloudfront_distribution.website
aws_cloudfront_origin_access_control.website
aws_cloudwatch_log_group.chat_lambda
aws_cognito_user.allowed[0]
aws_cognito_user_pool.chatbot
aws_cognito_user_pool_client.chatbot
aws_iam_role.chat_lambda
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

月額試算:<br>
前提：
質問数：100人 × 10回/日 × 30日 ＝ 30,000回／月
入力：100字 ≒ 100トークン → 1,000回で 0.1M（10万）トークン
出力：500字 ≒ 500トークン → 1,000回で 0.5M（50万）トークン
単価：入力 $0.06、出力 $0.24（100万トークンあたり）

計算

3 × 0.06 ＋ 15 × 0.24 ＝ 約 $3.78／月（約570円）

- AI ツールを使った箇所と、自分で確かめた範囲：<br>
月額試算の前提はAIに考えてもらい、計算は自分で行った。<br>
- 気づき・疑問：AmazonのモデルはClaudeとかに比べて安かった。<br>

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
同じ入力に対する回答の変化を見るために、tempelatureの値を0.7から0.1に変えた。
- plan の差分（最後の行と、変わるリソース）：<br>
# aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
      ~ last_modified                  = "2026-12-03T00:59:48.127+0000" -> (known after apply)
      ~ source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM=" -> "C12VNfbgrxf+IxIqSgVDTeya4+XJayzudygPkYSZzLA="
        tags                           = {}
        # (30 unchanged attributes hidden)

        # (4 unchanged blocks hidden)
    }

Plan: 0 to add, 1 to change, 0 to destroy.
- 変更の前後の結果（同じ質問での違い）：<br>
質問：AIとは何ですか？<br>
回答１回目（変更前）：<br>
AI（人工知能）は、人間の知能を模倣し、人間のように学習、推論、問題解決を行うコンピューターシステムのことです。AIの主な目的は、複雑なタスクを自動化し、人間の介入を最小限に抑えることです。

AIは、機械学習、深層学習、自然言語処理、知識表現、ロボット工学などの分野で発展しています。これらの分野は、コンピューターがデータから学習し、人間のような思考プロセスをシミュレートするのに役立ちます。

AIは、多くの分野で応用されており、医療、金融、教育、エンターテインメント、セキュリティなど、様々な業界で活用されています。例えば、医療では、AIが画像診断や薬物開発に使用され、金融では、AIが取引の自動化や詐欺検出に使用されています。

AIは、人間の生活をより便利にし、生産性を向上させる可能性がありますが、同時に、AIがもたらすリスクや倫理的問題にも注意を払う必要があります。AIの開発と活用は、社会全体で協力して取り組む課題です。

回答２回目（変更前）：<br>
AI（人工知能）は、コンピューターシステムが人間の知能を模倣し、学習、推論、問題解決を行うことを可能にする技術のことです。AIは、機械学習、深層学習、自然言語処理、知識表現、ロボット工学などの分野で発展しており、これらの分野は、コンピューターがデータから学習し、人間のような思考プロセスをシミュレートするのに役立ちます。

AIは、様々な分野で応用されており、医療、金融、教育、エンターテインメント、セキュリティなど、多くの業界で活用されています。例えば、医療では、AIが画像診断や薬物開発に使用され、金融では、AIが取引の自動化や詐欺検出に使用されています。

AIは、人間の生活をより便利にし、生産性を向上させる可能性がありますが、同時に、AIがもたらすリスクや倫理的問題にも注意を払う必要があります。AIの開発と活用は、社会全体で協力して取り組む課題です。

AIの分野は、急速に発展しており、新しい技術やアプリケーションが絶えず開発されています。AIの将来は、多くの人々が興味を持ち、研究や開発に取り組んでいます。
回答１回目（変更後）：<br>
AI（人工知能）とは、コンピューターや機械が人間のような知的プロセスを模倣し、実行する技術のことです。これには、学習、推論、問題解決、自然言語処理、視覚認識などが含まれます。AIの主な目的は、複雑なタスクを自動化し、人間の介入を最小限に抑えることです。

AIの主な分野には以下が含まれます：

1. **機械学習**：コンピューターがデータから学習し、パターンを認識し、予測を行う能力。

2. **深層学習**：機械学習の一種で、人工ニューラルネットワークを使用して複雑なパターンを学習する技術。

3. **自然言語処理（NLP）**：コンピューターが人間の言語を理解し、生成する能力。

4. **コンピュータービジョン**：コンピューターが画像や動画を解析し、理解する能力。

5. **ロボティクス**：AIが組み込まれたロボットが物理的なタスクを実行する能力。

AIは様々な分野で応用されており、例えば医療、金融、交通、エンターテイメント、教育など、多くの産業で革新をもたらしています。ただし、AIの開発と展開には倫理的な課題や社会的影響も伴うため、責任ある使用が求められています。
回答２回目（変更後）：<br>
AI（人工知能）とは、コンピューターや機械が人間のような知的プロセスを模倣し、実行する技術のことです。これには、学習、推論、問題解決、自然言語処理、視覚認識などが含まれます。AIの主な目的は、複雑なタスクを自動化し、人間の介入を最小限に抑えることです。

AIの主な分野には以下が含まれます：

1. **機械学習**：コンピューターがデータから学習し、パターンを認識し、予測を行う能力。

2. **深層学習**：機械学習の一種で、人工ニューラルネットワークを使用して複雑なパターンを学習する技術。

3. **自然言語処理（NLP）**：コンピューターが人間の言語を理解し、生成する能力。

4. **コンピュータービジョン**：コンピューターが画像や動画を解析し、理解する能力。

5. **ロボティクス**：AIが組み込まれたロボットが物理的なタスクを実行する能力。

AIは様々な分野で応用されており、例えば医療、金融、交通、エンターテイメント、教育など、多くの産業で革新をもたらしています。ただし、AIの開発と展開には倫理的な課題や社会的影響も伴うため、責任ある使用が求められています。

AIの具体的な例としては、以下のようなものがあります：

- **チャットボット**：顧客サービスや情報提供のために自然言語処理技術を使用する。

- **推薦システム**：NetflixやAmazonなどのプラットフォームで、ユーザーの嗜好に基づいて映画や商品を推薦する。

- **自動運転車**：コンピュータービジョンと機械学習を使用して、道路状況を解析し、運転を支援または自動化する。

- **医療診断**：画像解析技術を使用して、X線やMRIスキャンを分析し、病気を診断する。

AIの研究と開発は急速に進化しており、今後もさらに多くの分野で応用が広がることが期待されています。

- 戻し方と、戻した結果：<br>
上の記録した変更をもとに書き戻した。
挙動が元に戻った。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：gemini-3.5-flash-lite
- API の仕様（認証・リクエストとレスポンスの形）：<br>
ヘッダー x-goog-api-key で認証し、POST …/models/<モデル>:generateContent に contents（role は user／model、本文は parts[].text）と generationConfig を送ると、回答が candidates[0].content.parts[0].text、トークン数が usageMetadata で返ります
- API キーの渡し方：Secret Managerで渡した。
- 観測した失敗と、その原因・修正の根拠：<br>
terraform plan で「reading Secrets Manager Secret (aie-day7/gemini-api-key): couldn't find resource」が出て失敗しました。原因は、data がシークレットを探すだけで作らないのに、us-east-1 にそのシークレットが無かったことです。そこで aws secretsmanager create-secret --region us-east-1 で先に作り、list-secrets で存在を確認してから plan をやり直しました。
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

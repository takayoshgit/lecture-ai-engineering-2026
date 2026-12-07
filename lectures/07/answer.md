# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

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


- STEP 4 の apply の最後の行：

- STEP 4 の `cloudfront_distribution_id`："E2KCBN25ON35KG"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

Bedrock response: {"output": {"message": {"content": [{"text": "LLM（Large Language Model）の今後の役割は、非常に多岐にわたり、以下のような分野で重要な役割を果たすと期待されています。\n\n### 1. 自然言語処理 (NLP)\nLLMは、テキスト生成、機械翻訳、チャットボット、感情分析、要約生成などの分野で、より高度で人間に近い対話を可能にします。これにより、より自然なコミュニケーションが実現し、顧客サービスやサポートの質が向上します。\n\n### 2. 教育\nLLMは、パーソナライズされた学習体験を提供し、生徒が個々のニーズや学習スタイルに合わせた教育リソースを利用できるようにします。また、教師の負担を軽減し、より効率的な教育プロセスを支援します。\n\n### 3. 医療\n医療分野では、LLMが電子健康記録の解析、診断支援、患者とのコミュニケーションなどに活用されます。これにより、医療従事者の効率を高め、患者のケアの質を向上させることができます。\n\n### 4. ビジネス分析\n企業は、LLMを使用して顧客データや市場トレンドの分析を行い、より効果的な戦略を立てることができます。例えば、消費者行動の予測、カスタマーフィードバックの分析、市場の動向の把握などに役立ちます。\n\n### 5. クリエイティブ産業\nLLMは、クリエイティブな分野でも大きな役割を果たす可能性があります。例えば、脚本の生成、音楽の作曲、アート作品の生成など、創作プロセスを支援し、新たな創造性を促進します。\n\n### 6. セキュリティ\nLLMは、詐欺やサイバー攻撃の検出、セキュリティ脅威の分析にも活用されます。リアルタイムで脅威を監視し、迅速な対応を可能にします。\n\n### 7. 自動化\n様々な業務における自動化においても、LLMは大きな役割を果たします。例えば、文書作成、データ入力、顧客サポートなど、多くのタスクを自動化し、業務効率を向上させることができます。\n\n### 課題と展望\nしかし、LLMの活"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 284, "outputTokens": 512, "totalTokens": 796, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T07:54:04.019000+00:00 2026/12/07/[$LATEST]0a4c9c30922d4ecbbf550845d4390d97 REPORT RequestId: 333c4bfc-1d9f-4776-9c5e-997bdd8d41f8      Duration: 3021.24 ms    Billed Duration: 3022 ms        Memory Size: 128 MB     Max Memory Used: 90 MB

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
LambdaからAmazon Bedrockを呼び出し、回答が生成されることを確認した。
使用モデル：us.amazon.nova-lite-v1:0
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
公開範囲ーURLを知っている人がアクセス可能。
構成ー
役割　AWSサービス
Web画面の配信　CloudFront
静的ファイルの保存　S3
ユーザー認証　Cognito
APIの受付　API Gateway
バックエンド処理　Lambda
LLMによる推論　Amazon Bedrock
ログの記録　CloudWatch Logs
権限管理　IAM
- AI ツールを使った箇所と、自分で確かめた範囲：
AIツールは内容を読み解くのに利用した。何を行われているかの理解が不足していると強く感じた。
- 気づき・疑問：
コードの実行はProblem.md通りにやっていけば問題なくできるが、何がどう動いているか、どのコードかなど理解できない部分も非常に多かった。特に何が行われているかをAIに読み解かせる部分が多かった。どこを渡してはいけないかも苦労した。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 
- `terraform destroy` の最後の行：
aws_s3_bucket.website: Destruction complete after 1s
Releasing state lock. This may take a few moments...
Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
バケット simplechat-tfstate-*********-us-east-1 を削除しました。
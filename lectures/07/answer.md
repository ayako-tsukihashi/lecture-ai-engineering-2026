# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：

```text
Plan: 36 to add, 0 to change, 0 to destroy.
```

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

- STEP 4 の apply の最後の行：

```text
Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
```

- STEP 4 の `cloudfront_distribution_id`：`E1YC751W6VXWL7`

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`

- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
```
2026-12-06T04:58:52.906000+00:00 2026/12/06/[$LATEST]5faa849f49064decb16243e598dc1945 Using model: us.amazon.nova-lite-v1:0
2026-12-06T04:58:56.939000+00:00 2026/12/06/[$LATEST]5faa849f49064decb16243e598dc1945 Bedrock response: {"output": {"message": {"content": [{"text": "AIとは人工知能（Artificial Intelligence）の略称です。人工知能とは、コンピュータやロボットなどの機械が人間に類似した知的機能を持つようにする技術や研究分野を指します。AIは、以下のような能力や機能を含むことが多いです：\n\n1. **機械学習**：データからパターンを学習し、それに基づいて予測や分類を行う能力。\n2. **自然言語処理**：人間の言語を理解し、生成する能力。\n3. **知識表現**：情報を体系化し、推論を行う能力。\n4. **感覚処理**：カメラやマイクなどのセンサーを通じて得られたデータを解析する能力。\n5. **計画と行動**：目標を達成するために計画を立て、行動を実行する能力。\n\nAIはさまざまな分野で応用されており、以下のような例が挙げられます：\n\n- **医療**：画像診断、薬物発見、個別化医療などの分野でAIが活用されています。\n- **金融**：詐欺検出、自動取引、リスク評価などの分野でAIが使用されています。\n- **交通**：自動運転車、交通管理システムなど、AIが交通の効率化に貢献しています。\n- **エンターテインメント**：レコメンデーションシステム、ゲーム内のAIキャラクターなど、エンターテインメント分野でもAIが活躍しています。\n\nAIは急速に進化しており、今後もさらなる発展が期待されています。ただし、AIの普及に伴い、倫理的・社会的課題も議論されています。これらの課題を適切に解決することが重要です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 378, "totalTokens": 380, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T04:58:56.947000+00:00 2026/12/06/[$LATEST]5faa849f49064decb16243e598dc1945 REPORT RequestId: 43287a2e-9fcc-471a-8e5e-f144208bfc24  Duration: 5808.77 ms    Billed Duration: 6138 ms        Memory Size: 128 MB     Max Memory Used: 92 MB        Init Duration: 328.94 ms
2026-12-06T05:00:11.806000+00:00 2026/12/06/[$LATEST]5faa849f49064decb16243e598dc1945 Using model: us.amazon.nova-lite-v1:0
2026-12-06T05:00:13.176000+00:00 2026/12/06/[$LATEST]5faa849f49064decb16243e598dc1945 Bedrock response: {"output": {"message": {"content": [{"text": "AI（人工知能）は、人間の知能を模倣したり、人間が行う複雑なタスクを自動化したりするコンピューターシステムのことです。AIは、機械学習、深層学習、自然言語処理、コンピュータービジョンなどの技術を使用して、データを分析し、パターンを認識し、意思決定を行います。AIは、チャットボット、音声認識、画像認識、自動運転車、医療診断システムなどの多くのアプリケーションで使用されています。AIは、データを学習し、それに基づいて行動を改善する能力を持っており、人間の介入を最小限に抑えたり、完全に自動化されたシステムを実現したりすることができます。ただし、AIには限界もあり、人間の感情や創造性、直感を完全に再現することはまだできません。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 5, "outputTokens": 190, "totalTokens": 195, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T05:00:13.187000+00:00 2026/12/06/[$LATEST]5faa849f49064decb16243e598dc1945 REPORT RequestId: fb1c5f0b-7ba5-47fe-ae38-c8771cb9e55c  Duration: 1399.11 ms    Billed Duration: 1400 ms        Memory Size: 128 MB     Max Memory Used: 92 MB

```

- 気づき・疑問：

Terraformのplanでは、36件のリソースが新規作成され、変更・削除はないことを確認した。applyの結果も36件の作成であり、作成件数はplanと一致していた。適用前に変更内容を確認し、適用後に実行結果と照合する流れを理解した。

認証情報を付けずにAPIへアクセスすると、HTTP 401が返ることを確認した。一方、LambdaのログにはAmazon Nova Liteによる回答が記録されていた。モデルから応答を得られることに加え、未認証のアクセスが拒否されることも確認する必要があると理解した。

CloudWatch Logsから、使用モデル、入出力トークン数、Lambdaの実行時間を確認できた。Lambdaの実行時間（Duration）は約5.81秒と約1.40秒であったが、出力トークン数も378と190で異なっていた。今回の結果だけでは時間差の原因を特定できないため、性能を比較する際には、質問などの条件をそろえて複数回計測する必要があると考えた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか： 発展2

- やったこと：

Terraformを用いて、Cognito認証付きのLLMチャットアプリをAWS上に構築し、planとapplyの内容、未ログイン時のAPI応答、Lambdaのログを確認した。

実装では、使用モデルをNova LiteからNova Microへ変更し、同じ質問に対する回答内容、トークン数、実行時間を比較した。その後、モデルをNova Liteへ戻し、ログで復旧を確認した。

発展1では、CodespacesからGemini APIへ最小のリクエストを送り、リクエスト・レスポンスの構造を確認した。続いてLambdaからGemini APIを呼び出すように変更し、APIキーをSecrets Managerで管理した。画面の回答とLambdaのログで動作を確認した後、Bedrockを呼び出す構成へ戻した。

発展2では、Lambdaの公開バージョンとエイリアスliveを用いてカナリア配信を行い、バージョン別の呼び出し回数、エラー、回答本文、終了理由、実行時間を確認し、事前に決めた基準に基づいて切り戻しを行った。

さらに、GitHub Copilotにファイル編集、コマンド実行、ログ集計を担当させ、人が3段階で報告を確認して判断する運用を試した。Nova Liteの出力上限を512から16へ変更したGreenでは、4件すべてに回答の途中終了が認められたため、品質不合格と判断した。承認した保存planでBlueへ切り戻し、エイリアスの設定と3回の呼び出し結果から、バージョン1への配信復帰と正常な応答を確認した。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

演習でTerraformを用いてAWS上にチャットアプリをデプロイし、planとapplyの結果、認証情報を付けないAPIへのアクセス結果、Lambdaの実行ログを記録した。これらの結果と配布コードを基に、アプリの動作・公開範囲・構成を整理し、利用回数を仮定してNova Liteの月額推論料金を試算した。

1．動作

planは Plan: 36 to add, 0 to change, 0 to destroy.、applyは Apply complete! Resources: 36 added, 0 changed, 0 destroyed. であり、作成件数が一致した。

使用モデルは us.amazon.nova-lite-v1:0、設定したリージョンは us-east-1 である。CloudWatch Logsに、使用モデル、Bedrockの回答、入出力トークン数、Lambdaの実行時間が記録されていることを確認した。2026年12月6日の2回の記録は、以下のとおりである。

| 項目 | 1回目 | 2回目 |
|---|---:|---:|
| `Using model:` のログ時刻（日本時間） | 13:58:52.906 | 14:00:11.806 |
| 入力トークン数 | 2 | 5 |
| 出力トークン数 | 378 | 190 |
| 合計トークン数 | 380 | 195 |
| Lambdaの `Duration` | 5808.77 ms | 1399.11 ms |
| `Init Duration` | 328.94 ms | 記載なし |

Lambdaのメモリ設定は128 MBである。Duration は初期化処理を除いたハンドラーの実行時間であり、ブラウザで質問してから回答が表示されるまでの時間を直接測定した値ではない。2回の実行では入出力トークン数も異なるため、時間差の原因を初期化の有無だけで説明することはできない。

2．公開範囲

配布コードでは、CloudFrontを通じて画面を配信し、画面URLにはインターネットから到達できる構成である。画面ファイルを保存するS3バケットは直接公開せず、CloudFrontからの読み取りを許可する。

回答生成を行う POST /chat にはCognitoの認証トークンが必要である。演習で、認証情報を付けずにAPIへPOSTしたところ、HTTP/2 401 が返ることを確認した。利用者自身によるサインアップは無効であり、allowed_emails に指定した利用者をTerraformで作成する構成である。

なお、CORSのための OPTIONS には認証なしで応答するが、これはチャットの回答を生成する処理とは別である。画面へ到達できることと、回答生成APIを利用できることを区別する必要がある。

3．構成

構成は、配布されたTerraformコードと演習で得られた実行結果に基づいて整理した。主な役割と、配布コードで定義されている代表的なリソースの対応は次のとおりである。

| 役割・サービス | 代表的なTerraformリソース |
|---|---|
| 画面の配信：CloudFront | `aws_cloudfront_distribution.website` |
| 画面ファイルの保存：S3 | `aws_s3_bucket.website` |
| 利用者の認証：Cognito | `aws_cognito_user_pool.chatbot` |
| APIの入口：API Gateway | `aws_api_gateway_rest_api.chatbot` |
| APIの認証 | `aws_api_gateway_authorizer.cognito` |
| アプリの処理：Lambda | `aws_lambda_function.chat` |
| 実行ログの保存：CloudWatch Logs | `aws_cloudwatch_log_group.chat_lambda` |

API Gatewayが認証済みのリクエストをLambdaへ渡し、Lambdaが設定されたモデルIDを用いてAmazon BedrockのNova Liteを呼び出して回答を生成する。Nova Liteのモデル自体を、このTerraformで新しく作成しているわけではない。

このほかに、Terraformのstateを保存するS3バケットがある。このバケットは画面用のバケットとは別であり、セットアップスクリプトで作成する。

4．月額試算

試算上の利用量として、100人が1日に10回、月20日利用し、月間の質問数が20,000回となる場合を仮定した。これは実際の利用者数や実測した月間利用量ではない。

1回当たりの利用量には、今回の2回のログの平均である、入力3.5トークン、出力284トークンを仮に用いた。2026年12月6日に確認したNova Liteの us-east-1 における標準オンデマンド単価は、入力100万トークン当たり0.06米ドル、出力100万トークン当たり0.24米ドルである。

| 内訳 | 月間トークン数 | 月額料金 |
|---|---:|---:|
| 入力 | 70,000 | 0.0042米ドル |
| 出力 | 5,680,000 | 1.3632米ドル |
| 合計 | 5,750,000 | 1.3674米ドル |

この前提での推論料金は、月約1.37米ドルとなる。これは無料利用枠やクレジット等を差し引く前のBedrockの推論料金のみであり、システム全体の月額費用ではない。Lambda、API Gateway、CloudFront、S3、CloudWatch Logs等の料金は別途発生する。税や為替換算も反映していない。

また、2件の短い試行を月間利用へ当てはめた概算である。継続会話では過去の発言も入力に含まれるため、単発の質問より入力トークン数が増える場合がある。質問・回答の長さ、利用回数、再試行の有無などによって実際の費用は変化する。

- AI ツールを使った箇所と、自分で確かめた範囲：

AIツールを、ログ項目の意味の整理、料金の調査・試算に利用した。自分で行った範囲は、演習でのTerraformのplan・applyの実行、未認証APIへのアクセス、Lambdaのログの取得と記録である。

- 気づき・疑問：

アプリが回答を返すことに加え、認証情報を付けない要求が拒否されることを確認する意義を学んだ。また、画面配信、認証、APIの入口、アプリの処理、回答生成、ログ保存の役割を分けて整理することで、どのサービスが何を担うかを理解しやすくなった。

費用については、質問数だけでなく、入力・出力トークン数と会話履歴の長さを前提として示す必要があると分かった。今回の約1.37米ドルという値は少数の試行に基づく推論料金の概算であり、実際の利用を想定する際には、代表的な質問や継続会話でもトークン数を測定し、推論以外のサービス料金も含めて評価する必要があると考えた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：

Lambdaで使用するモデルを、`us.amazon.nova-lite-v1:0`（Nova Lite）から`us.amazon.nova-micro-v1:0`（Nova Micro）へ変更した。

モデルの違いによって、回答内容、使用トークン数、Lambdaの処理時間にどのような差が生じるかを確認するためである。変更前後のログの `Using model:` を確認し、それぞれのモデルで回答が生成されたことを確かめた。

- plan の差分（最後の行と、変わるリソース）：

plan の集計行は以下のとおりであった。

 ```text
Plan: 0 to add, 1 to change, 0 to destroy.
 ```

変更対象は `aws_lambda_function.chat` の1件であり、既存リソースの更新（update in-place）であった。リソースの新規作成・削除はなく、Lambdaの環境変数 `MODEL_ID` が以下のように変更される計画であった。

```text
# aws_lambda_function.chat will be updated in-place

~ "MODEL_ID" = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
```

また、出力値の `model_id` も、同じくLiteからMicroへ変更されることを確認した。

- 変更の前後の結果（同じ質問での違い）：

比較に使用した質問：

「Terraformのplanとapplyの違いを、初心者向けに約200字で説明してください。planは変更内容の確認、applyは実際の適用であることを含めてください。」

Terraformの `plan` と `apply` の違いについて、変更前後の回答を比較した。

・Nova Lite

Terraformはインフラストラクチャをコードとして管理するツールです。Terraformで「plan」と「apply」というコマンドは、インフラストラクチャの変更を管理する上で重要な役割を果たします。「plan」コマンドは、指定したTerraform設定ファイルをもとに、クラウドサービスやネットワーク機器などのインフラがどのように変更されるかをシミュレートし、変更内容を表示します。これにより、ユーザーは変更がどのような影響を与えるかを事前に確認できます。一方、「apply」コマンドは、ユーザーが「plan」で確認した変更内容を実行し、実際のインフラに適用します。つまり、「plan」は変更の確認、「apply」は変更の実行という役割を果たします。これらのコマンドを適切に使い分けることで、インフラストラクチャの変更を安全かつ効率的に管理できます。

・Nova Micro

Terraformの`plan`と`apply`は、インフラストラクチャをコード化するための重要なコマンドです。`plan`は、変更を実施する前に、何を変更するかをプレビューするためのコマンドです。この段階では、Terraformがどのようなリソースを作成、変更、削除するかをリストとして表示します。この計画は、変更が想定通りに実行されるかどうかを確認するためのものです。一方、`apply`は、`plan`で示された変更を実際に適用するコマンドです。`apply`を実行すると、Terraformは`plan`で示された変更をリアルなインフラストラクチャに反映させます。つまり、`plan`は変更内容の確認、`apply`は実際の変更の適用を意味します。

Nova Liteは、Terraformがインフラストラクチャをコードとして管理するツールであることから説明し、変更の影響を事前に確認する意義にも言及していた。Nova Microは、planで確認する対象として、リソースの「作成・変更・削除」を具体的に示していた。両モデルとも、planは変更予定の確認、applyは実際の適用であるという基本的な役割の違いを説明していた。

ログで確認した結果は以下のとおりである。

  | 項目 | 変更前：Nova Lite | 変更後：Nova Micro |
  |---|---:|---:|
  | 入力トークン数 | 41 | 41 |
  | 出力トークン数 | 198 | 175 |
  | 合計トークン数 | 239 | 216 |
  | Duration | 7213.21 ms | 6233.93 ms |
  | Init Duration | 406.24 ms | 391.02 ms |
  | メモリ設定 | 128 MB | 128 MB |
  | 最大メモリ使用量 | 92 MB | 92 MB |
  | stopReason | end_turn | end_turn |

使用モデルは、それぞれ以下のログで確認した。

 ```text
  変更前：
  Using model: us.amazon.nova-lite-v1:0

  変更後：
  Using model: us.amazon.nova-micro-v1:0
```

今回の測定では、Microの出力トークン数はLiteより23トークン少なく、Durationは979.28 ms（約0.98秒、約13.6％）短かった。両モデルの `stopReason` は `end_turn` であり、回答生成が完了していた。

ただし、各モデル1回ずつの測定であり、回答の長さや実行時の条件も異なるため、この結果だけでモデルの一般的な速度や回答品質の優劣は判断できない。今回の質問では、Microでも基本的な説明が得られ、より少ない出力トークン数で回答が生成されたことを確認した。

- 戻し方と、戻した結果：

使用モデルをNova Microから、変更前のNova Liteへ戻した。復元用のplanでは、`aws_lambda_function.chat` の環境変数 `MODEL_ID` が以下のように変更されることを確認した。

```text
# aws_lambda_function.chat will be updated in-place

~ "MODEL_ID" = "us.amazon.nova-micro-v1:0" -> "us.amazon.nova-lite-v1:0"
```

復元時のplanの集計行は以下のとおりであり、既存のLambda関数の更新1件で、新規作成・削除はなかった。

```text
Plan: 0 to add, 1 to change, 0 to destroy.
```

出力値の `model_id` も、MicroからLiteへ変更される計画であった。

復元後に再度質問を送り、新しい実行ログで以下を確認した。

```text
Using model: us.amazon.nova-lite-v1:0
```

BedrockからTerraformのplanとapplyの違いについて回答が返り、`stopReason` は `end_turn` であった。復元後の実行結果は以下のとおりである。

  | 項目 | 復元後のNova Lite |
  |---|---:|
  | 入力トークン数 | 41 |
  | 出力トークン数 | 212 |
  | 合計トークン数 | 253 |
  | Duration | 6252.38 ms |
  | Init Duration | 403.46 ms |
  | stopReason | end_turn |

以上より、モデルがNova Liteに戻り、復元後も回答を生成できることを確認した。
最後に `terraform plan` を実行し、`No changes. Your infrastructure matches the configuration.` と表示されたことを確認した。モデルの復元後に、適用すべき変更が残っていないことを確かめた。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：

LLMの接続先をAmazon BedrockからGemini APIへ変更した。
使用したモデルは `gemini-3.5-flash-lite` である。
最初にCodespacesからcurlで最小のリクエストを送り、APIの認証方法と入出力の形式を確認した。
その後、Lambdaの処理を変更し、チャット画面からもGeminiの回答を取得できることを確認した。

- API の仕様（認証・リクエストとレスポンスの形）：

Gemini APIの `generateContent` をHTTPSのPOSTで呼び出し、`x-goog-api-key` ヘッダーにAPIキーを設定して認証した。

リクエストでは、会話を `contents` に格納し、各発言の本文を `parts` の `text` として送信した。画面とのやりとりでは役割を `user`・`assistant` とし、Geminiへ送信するときに `assistant` を `model` へ変換した。回答本文は `candidates[0].content.parts` のテキストから取り出した。トークン数は `usageMetadata`、終了理由は `finishReason` で確認した。取得した回答を、既存の画面が利用する `response` と`conversationHistory` の形式で返した。

- API キーの渡し方：

Codespacesの環境変数 `GEMINI_API_KEY` の値を、AWS CLIでSecrets Managerの `simplechat/gemini-api-key` に保存した。TerraformではAPIキーの値を扱わず、シークレットのARNをLambdaの環境変数`GEMINI_API_KEY_SECRET_ARN` に設定した。また、Lambdaの実行ロールに、対象シークレットへの
  `secretsmanager:GetSecretValue` 権限を追加した。Lambdaは実行時にSecrets Managerからキーを取得し、同じ実行環境内で再利用する構成とした。

- 観測した失敗と、その原因・修正の根拠：

今回確認したCodespacesからの直接呼び出しと、Lambda経由の呼び出しでは、APIへの接続・認証・応答の取得に関するエラーは観測しなかった。

一方、生成された文章には以下の点が認められた。

Codespacesからの直接呼び出しでは、「桃太郎の話を3行で教えて」という指定に対して、改行のない1文が返された。あらすじは得られたが、指定した形式には沿っていなかった。

Lambda経由では、3つの文に分かれた回答が得られたものの、最後の文に「おばいさんレ」という不自然な表記が認められた。文脈上は「おばあさん」を意図した表記と考えられるが、原因は今回の結果だけでは特定できない。

実行結果には元の出力を残し、APIへの接続成功に加えて、形式の指定を守っているか、日本語に不自然な表記がないかを別に確認した。

- 動作の結果（Lambda のログなど）：

① Codespacesからの最小リクエスト

以下のコマンドで、Gemini APIへ直接リクエストを送信した。

  ```bash
  curl -s "https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent" \
    -H "x-goog-api-key: $GEMINI_API_KEY" \
    -H "Content-Type: application/json" \
    -d '{"contents":[{"role":"user","parts":[{"text":"桃太郎の話を3行で教えて"}]}]}'
  ```

`candidates[0].content.parts[0].text` に、以下の回答が返された。

> おばあちゃんが川から拾った桃から生まれた桃太郎が、犬・猿・キジを仲間にして鬼ヶ島へ行き、見事に鬼を退治して宝物を持って村へ帰りました。

応答の `modelVersion` は `gemini-3.5-flash-lite`、`finishReason` は `STOP` であった。`usageMetadata` では、入力9トークン、出力46トークン、合計55トークンを確認した。

これにより、Lambdaへ組み込む前に、APIキーを使ってGeminiから回答を取得できることと、応答JSONから本文・モデル名・使用トークン数を確認できることを確かめた。

② Lambda経由での動作確認

Lambdaへ組み込んだ後、チャット画面から桃太郎の話を質問し、回答が表示されることを確認した。

使用モデルは以下のログで確認した。

  ```text
  Using model: gemini-3.5-flash-lite
  ```

画面に表示された回答は以下のとおりである。誤記を含め、生成された内容をそのまま記録した。

  > 桃から生まれた桃太郎が、犬・猿・キジを仲間にして鬼ヶ島へ行き、見事に鬼を退治しました。
  >
  > 道中で出会った動物たちにきびだんごをあげて家来にするエピソードが有名です。
  >
  > 宝物を持ち帰った桃太郎は、おじいさんとおばいさんレと幸せに暮らしました。

③ 2段階の確認結果

  | 項目 | Codespacesから直接呼び出し | Lambda経由 |
  |---|---:|---:|
  | 入力トークン数 | 9 | 9 |
  | 出力トークン数 | 46 | 81 |
  | 合計トークン数 | 55 | 90 |
  | finishReason | STOP | STOP |
  | LambdaのDuration | 対象外 | 3310.30 ms |
  | LambdaのInit Duration | 対象外 | 364.04 ms |

直接呼び出しでは生成設定を指定せず、Lambda側では `maxOutputTokens` を512に設定した。また、各1回の生成結果であるため、回答の違いを呼び出し経路によるものとは判断できない。

Codespacesからの直接呼び出しではAPI単体の接続を確認し、Lambda経由では、質問の受け取り、Geminiへの送信、応答の解析、画面への返却までの処理を確認できた。

続けて、会話履歴を残した状態で「今の話を1行で要約してください」と質問し、追加の回答が得られることを確認した。

  > 桃太郎が犬・猿・キジと共に鬼ヶ島へ行き、鬼を退治して宝を持ち帰り幸せに暮らした話。

- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

Gemini APIからBedrockのNova Liteへ戻すため、Lambdaのコードと環境変数、およびGemini用のシークレット取得権限を元の構成に戻すplanを作成した。

planの最後の行は、以下のとおりであった。

```text
Plan: 0 to add, 1 to change, 1 to destroy.
```

planでは、`aws_lambda_function.chat` のコード・環境変数の更新と、`aws_iam_role_policy.chat_lambda_gemini` の削除が計画されていることを確認した。`MODEL_ID` は `gemini-3.5-flash-lite` から `us.amazon.nova-lite-v1:0` へ変更され、`GEMINI_API_KEY_SECRET_ARN` は環境変数から削除される内容であった。シークレット本体の削除は、このplanには含まれていなかった。

復元後の実行ログで、以下の行を確認した。

```text
Using model: us.amazon.nova-lite-v1:0
```

最初の確認では、Terraformのplanとapplyの違いを説明する回答を取得できたが、出力が512トークンに達し、`stopReason` は `max_tokens` となっていた。回答は途中で終了していた。

その後の確認では、以下の回答を取得した。

> Terraformの`plan`コマンドは、変更をシミュレートし、実行されるアクションを表示します。`apply`コマンドは、計画に基づいて実際の変更を実行します。

この実行では、入力33トークン、出力44トークン、合計77トークンであり、`stopReason` は `end_turn` であった。Nova Liteへの呼び出しと回答取得に加え、回答が完結することを確認した。

Lambdaの `Duration` は5518.03 ms、`Init Duration` は346.57 msであった。

今回の確認を通じて、モデルから回答を取得できたかだけでなく、回答が完結しているか、どの理由で生成が終了したかまで確認する必要があると分かった。

さらに、復元後に `terraform plan` を再実行し、`No changes. Your infrastructure matches the configuration.` と表示されることを確認した。

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：

教材のコマンドを使い、会話履歴を空にして、同じ入力「Hello」でエイリアスliveを30回呼び出す。

切り替えの条件は、以下のすべてを満たすこととする。

- 呼び出し失敗、アプリケーションエラー、タイムアウトがない。
- Blue・Greenの双方で、入力に対応した回答が返る。
- 回答本文を確認し、不自然な途中終了がない。
- コールドスタートを除いたDurationの中央値について、GreenがBlueの2倍を超えない。

Blue・Greenの双方で、コールドスタートを除いた実行が3件以上得られてから処理時間を比較する。
件数が不足する場合は30回ずつ追加し、最大90回まで観察する。
それでも判断に必要な件数が不足する場合は、切り替えを保留する。

条件を満たさない場合は、理由を記録してBlueへ切り戻す。

- 2-1 Green の変更：

使用モデルを `us.amazon.nova-lite-v1:0` から`us.amazon.nova-micro-v1:0` へ変更した。
Blueはバージョン1、Greenはバージョン2である。

`stable_version = "1"`、`canary_weight = 0.1` とし、Blueを主な呼び出し先にしたまま、Greenへ10%流す構成とした。

- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
    - エイリアス化：
    Plan: 3 to add, 3 to change, 2 to destroy.
    - カナリア：
    Plan: 0 to add, 2 to change, 0 to destroy.
    - 全量切り替え：
    未実施。事前に定めた判断基準を満たさなかったため見送った。
    - 切り戻し：
    Plan: 0 to add, 1 to change, 0 to destroy.

- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：

最初の30回ではBlueが27回、Greenが3回実行された。Greenの通常実行が2件であったため、同じ条件で30回追加した。追加分はBlueが28回、Greenが2回であった。

初回分と追加分のRequestIdに重複はなく、累計60回のうちBlueが55回、Greenが5回であった。

`Using model:` は、Blueのバージョン1で`us.amazon.nova-lite-v1:0`、Greenのバージョン2で`us.amazon.nova-micro-v1:0` となっていた。

初期化を伴う実行は、累計で各版2件ずつであった。それらを除いた通常実行は、Blueが53件、Greenが3件となり、両版で通常実行を3件以上確認できた。

通常実行のDuration中央値は、Blueが597.41 ms、Greenが386.03 msであり、GreenはBlueの約0.65倍であった。この値は、初回分と追加分の通常実行をまとめて算出した。

添付ログの範囲では、エラーやタイムアウトの表示を認めなかった。Greenの5件はすべて `end_turn` で終了し、Helloに対応した挨拶や支援の申し出を返していた。

一方、Blueでは54件が `end_turn`、1件が `max_tokens` で終了していた。この1件は出力が512トークンに達し、回答が文の途中で終了していた。

途中終了した実行は初期化を伴っていたため、通常時の処理時間の集計からは除外したが、回答品質の評価には含めた。

この結果から、呼び出しの成否、処理時間、回答品質をそれぞれ確認する必要があると分かった。

- 2-1 切り替えたか、切り戻したか、その理由：

Greenへの全量切り替えを見送り、Blueへ100%戻す設定を適用した。

カナリアの観察では、必要な件数と処理時間の条件は満たしたが、Blueで1件、回答の不自然な途中終了を確認した。すべての条件を満たすことを切り替えの条件としていたため、事前基準に従って切り戻しを選択した。

stable_versionは1のままとし、canary_weightを0.1から0へ変更した。planでは、aws_lambda_alias.liveのrouting_configが削除され、バージョン2への10%の振り分けが解除されることを確認した。

applyの結果は次のとおりであった。

```text  
Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
```

なお、途中終了はBlueで観察されたものであり、Greenが原因であるとは判断していない。また、Blueへの切り戻しによって、この回答品質の問題が解消されたことを確認したものではない。

- 2-1 切り戻しにかかった時間：

 12.001秒であった。time terraform apply day7.tfplan のrealを記録した。測定範囲はapply開始から終了までであり、編集、planの確認、適用後の動作確認にかかった時間は含まない。

切り戻し時のplanは、次のとおりであった。

```text
Plan: 0 to add, 1 to change, 0 to destroy.
```

変更対象はaws_lambda_alias.liveのみであり、
バージョン2へ10%を振り分けるrouting_configが削除された。

applyの結果は、次のとおりであった。

```text
Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
```

切り戻し後の動作確認：
CloudWatch Logsで、重複のない30件の実行ログを確認した。すべてのログで実行バージョンは1であり、Using modelはus.amazon.nova-lite-v1:0であった。

30件すべてでstopReasonはend_turnであり、max_tokensによる終了はなかった。回答本文も確認し、「Hello」に対応した挨拶が返り、不自然な途中終了がないことを確かめた。取得したログの範囲では、エラー・タイムアウトの表示もなかった。

コールドスタートは1件であった。これを除いた29件のDuration中央値は620.86 msであった。

先のカナリア観察でBlueに認められた回答の途中終了は、今回の30件では再発しなかった。ただし、回答生成の処理を修正したわけではないため、途中終了の原因が解消されたとは判断していない。

get-aliasでも、FunctionVersionが1であり、バージョン2への追加振り分けがないことを確認した。

- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：

liveはBlue100%を維持し、アプリの接続先に使わない検証用エイリアスrollback_checkで確認した。

Terraformでrollback_checkをバージョン2に設定した後、AWS CLIでバージョン1へ切り戻した。Terraformのコードを変更せずにplanを実行すると、function_versionを"1"から"2"へ戻す変更が提案された。

```text
Plan: 0 to add, 1 to change, 0 to destroy.
```

このplanは適用せず、切り戻した実環境のバージョン1を採用し、Terraformのコードもバージョン1に変更した。新しく作成したplanで変更がないことを確認し、そのplanを適用してstateも整合させた。

教材例はliveをCLIで2へ変更するためplanが2→1となるが、今回は検証用エイリアスをCLIで2→1へ戻したため、planの向きは1→2であった。

Terraform外で切り戻した後は、コードの意図も確認しないと、次のapplyで切り戻しが取り消され得ることを確認した。

- 2-2 使った AI と、指示（貼り付け）：

使用したAIはGitHub Copilotである。GitHub CodespacesのVS Code画面右側にあるチャット欄から、ファイル編集とコマンド実行を依頼した。

最初に与えた指示は以下のとおりである。

```text
  第7回宿題の発展2-2を行います。ファイル編集とコマンド実行を担当してください。

  リポジトリ：
  /workspaces/lecture-ai-engineering-2026
  Terraformの作業場所：
  /workspaces/lecture-ai-engineering-2026/simplechat/terraform
  教材：
  lectures/07/problem.md の発展2-1・発展2-2

  【開始状態】
  - ブランチはlec07。
  - エイリアスliveはBlueのバージョン1を100%呼ぶ。
  - BlueはAmazon Nova Lite、maxTokensは512。
  - Terraformのmodel_idもus.amazon.nova-lite-v1:0へ戻してある。
  - stable_versionは"1"、canary_weightは0。
  - 検証用エイリアスrollback_checkがあれば、変更しない。
  - 人が作成したanswer.mdの記録や既存の変更を保護する。
  開始時に実物とコードを読んで確認してください。番号や現在の状態を推測しないでください。
  実行先のアカウントをallowed_account_idsと比較し、報告には「一致／不一致」だけを書いてください。
  認証失敗や実行先の不一致がある場合は、AWS設定を変更せずに停止してください。

  【Greenの変更】
  simplechat/lambda/index.pyの、Bedrockへ渡すリクエストにあるmaxTokensを512から16へ変更する。
  model_id、temperature、topP、その他のアプリ設定は変更しない。
  maxTokens=16は途中終了の検出を観察するための意図的な設定である。
  途中終了を発見しても、勝手に512へ戻したり、別の修正を追加したりしない。
  stable_versionをBlueの"1"に固定し、canary_weightを0.1にする。
  保存planの名前はday7-ai-canary.tfplanとする。
  想定差分はLambda本体とliveエイリアスの2件の更新。削除・置き換えや他の変更があれば報告して停止する。
  公開されたGreenのバージョン番号は、適用後の実際の出力で確認する。

  【今回の判断基準：Greenを出す前に固定する】
  1. 呼び出し失敗、アプリケーションエラー、タイムアウト、空の回答がない。
  2. Greenの回答が入力に対応し、回答本文が自然に完結している。
  3. GreenでstopReasonがmax_tokensの回答が1件でもある、または回答が不自然に途中終了している場合は不合格とし、Blueへの切り戻しを提案する。
  4. Blueで途中終了などの品質問題を観察した場合も件数と本文の根拠を別に報告する。Greenの不合格を認めなくても、Blueの品質問題が再現した場合は全量切り替えを保留する。
  5. 品質条件を満たす場合に限り、コールドスタートを除いた実行がBlue・Greenで各3件以上得られてからDuration中央値を比較する。GreenがBlueの2倍を超えなければ速度条件を満たす。
  6. 会話履歴を空にし、同じ入力Helloでliveをまず30回呼ぶ。品質条件に違反せず件数だけが不足する場合は30回ずつ追加し、最大90回まで観察する。それでも不足する場合は判定保留とし、Blue100%に戻す案を報告する。
  7. 品質不合格が確定した場合は、速度比較の件数を満たすためだけの追加呼び出しを行わない。観察した事実と不足する情報を分けて報告する。

  【観察方法】
  教材と同じ、会話履歴を空にしたHelloのイベントで、エイリアスliveを呼ぶ。
  AWS CLIに渡すpayloadは次の形：
  '{"body":"{\"message\":\"Hello\",\"conversationHistory\":[]}"}'

  ExecutedVersionの件数だけで成功判定をしない。
  呼び出しコマンドの失敗、LambdaのFunctionError、返却payloadのstatusCodeとsuccessも確認する。
  CloudWatch LogsでUsing model、回答本文、stopReason、Duration、Init Durationをバージョン別に確認する。
  コールドスタートは速度計算から除くが、エラー・回答品質の評価には含める。
  RequestIdの重複を除き、観察開始時刻以降のこの実験のログで集計する。
  Blueには2-1の観察中、512トークン上限で途中終了した回答が1件あった。その後の30件では再発しなかったが、原因を修正したわけではない。
  今回もBlueとGreenを別々に集計する。
  一時的な応答・集計用ファイルは/tmpへ保存してよい。秘密を含む内容を公開リポジトリへ保存しない。

  【必ず停止する3つのタイミング】
  各段階の報告後、それぞれ私が「承認」と書くまで先へ進まない。
  ①や②の承認を、後の段階への包括的な承認と解釈しない。

  ① Greenを出すterraform applyの前
  - 実行先が想定アカウントと一致するか（IDは表示しない）。
  - リージョン。
  - 保存planの正確なファイル名。
  - planの最後の行、変更リソース、削除・置き換えの有無。
  - maxTokensが512から16へ変わること、モデルはNova Liteのままであること。
  - liveのBlue固定とGreen10%の設定。
  ここで停止する。承認後、指定された保存planだけを適用して観察へ進む。

  ② カナリア観察の後
  BlueとGreenそれぞれについて、次を表にして報告する：
  公開バージョン番号、呼び出し回数、呼び出し失敗・アプリケーションエラー・タイムアウト数、
  コールドスタート数、除外後の件数、比較可能ならDuration中央値、
  stopReasonの内訳、回答の途中終了・空の回答、本文を確認した結果。
  基準に照らし、切り替え／切り戻し／判定保留を理由とともに提案して停止する。
  この段階では配信先を変更しない。

  ③ 切り替え・切り戻しのterraform applyの前
  ②で私が承認した方針に従い、新しい保存planを作る。
  切り戻しならday7-ai-rollback.tfplan、切り替えならday7-ai-switch.tfplanとする。
  ファイル名、planの最後の行、変更リソース、配信先の変化を報告して停止する。
  ②の方向の承認だけでapplyを実行しない。
  ③の承認後に指定の保存planを適用し、get-alias、実行バージョン、ログで確認して最終報告する。
  切り戻しならstable_versionを"1"、canary_weightを0にし、maxTokensを同時に戻さない。
  時間を測る場合はapply開始から終了までなど測定範囲を示す。

  【操作範囲】
  - 承認された保存planだけをterraform applyへ渡す。-auto-approveを使わない。
  - terraform destroy、terraform state、force-unlock、AWS CLIによるリソース設定変更、aws configureを行わない。
  - AWS CLIは実行先・設定・ログの読み取りと、承認済みの観察のためのLambda呼び出しに使ってよい。
  - リポジトリで編集してよいファイルはsimplechat/terraform/terraform.tfvarsとsimplechat/lambda/index.pyだけ。
  - エイリアス用Terraform、API Gateway、IAM、answer.md、検証用rollback_checkを変更しない。
  - git reset、git clean、無断のgit restore、commit、push、PR作成を行わない。
  - 12桁のアカウントID、メールアドレス、キー、トークン、画面やAPIのURLを報告に含めない。
  - planを共有するときは教材の伏せ字化手順を使う。terraform.tfvars、state、バイナリplanをGitへ追加しない。
  - コマンドやファイルの一括実行で、承認待ちのapplyを先に実行しない。
  - 想定外の状態、基準の解釈の不足、必要なアクセスがない場合は、その理由を示して停止する。

  最初は開始状態の確認、必要な2ファイルの編集、保存plan作成まで行い、①の報告で停止してください。
```

- 2-2 ① デプロイの報告と、自分の判断：

【AIの報告】

実行先アカウントの照合は「一致」、リージョンは`us-east-1`であると報告された。開始時の`live`はBlueのバージョン1のみを指しており、バージョン1のモデルはNova Liteであった。検証用エイリアス`rollback_check`も存在していたが、変更対象には含めなかった。

Greenでは、モデルを`us.amazon.nova-lite-v1:0`のままとし、`index.py`の`maxTokens`を512から16へ変更した。また、`stable_version = "1"`でBlueを固定し、`canary_weight = 0.1`でGreenへの配信比率を10%にする設定とした。

保存planは`day7-ai-canary.tfplan`である。AIから、Terraformの終了コードは0、保存ファイルは空ではなく、`terraform show`で正常に読み取れることを確認したと報告された。

planの要約は次のとおりであった。

```text
Plan: 0 to add, 2 to change, 0 to destroy.
```

変更対象は`aws_lambda_function.chat`と`aws_lambda_alias.live`の2件であり、いずれも更新であった。リソースの削除・置き換えはなかった。

【自分の判断】

保存planの出力を確認し、Lambdaのコード更新と、`live`へのカナリア配信設定の追加が変更対象であることを確かめた。また、`index.py`の該当箇所で`maxTokens`が16になっていることを確認した。

planでは、新しい公開バージョン番号と、それを使う`additional_version_weights`が`known after apply`と表示されていたため、Greenの番号は推測せず、適用後の実際の結果で確認することとした。

変更対象が指定した範囲に収まっており、削除・置き換えもないことから、この保存planを適用してカナリア観察へ進むことが妥当と判断した。全量切り替えや切り戻しについては、この段階では判断せず、②の観察結果を確認する方針とした。

- 2-2 ② カナリアの状況の報告と、自分の判断：

【AIの報告】

適用後の配信先はBlueがバージョン1、Greenがバージョン4となり、Greenの重み付けは0.1であった。モデルは両方ともNova Liteである。

会話履歴を空にし、同じ入力「Hello」でエイリアス`live`を30回呼び出した。AIは、CloudWatch LogsのRequestId 30件を重複なく集計し、30件すべてでCloudWatchに記録された回答本文とInvokeの返却本文が一致したと報告した。

当初、AIは`stopReason`を取り出すJSONの階層を誤認していた。その後、Bedrock応答本文のトップレベルにある`stopReason`を参照するよう集計処理を修正し、既存ログから再集計した。訂正後の結果は次のとおりである。

  | 項目 | Blue v1 | Green v4 |
  |---|---:|---:|
  | 呼び出し回数 | 26回 | 4回 |
  | CLI呼び出し失敗 | 0件 | 0件 |
  | FunctionError | 0件 | 0件 |
  | 返却payloadのstatusCode・successの異常 | 0件 | 0件 |
  | タイムアウト | 0件 | 0件 |
  | 空の回答 | 0件 | 0件 |
  | コールドスタート | 1件 | 1件 |
  | コールドスタート除外後の件数 | 25件 | 3件 |
  | stopReason | `end_turn`：26件 | `max_tokens`：4件 |
  | 回答本文 | Helloへの回答として完結 | 4件すべて途中終了 |

Greenの回答例は、次のように文の途中で終了していた。

 > Hello! How can I assist you today? If you have any questions or need

Greenの4件すべてで`max_tokens`と回答本文の途中終了が確認されたため、AIはGreenを品質不合格とし、Blueへの切り戻しを提案した。

コールドスタートを除いた件数はBlue・Greenともに3件以上であったが、品質条件を満たさなかったため、事前の基準に従ってDuration中央値の比較は行わなかった。追加のカナリア呼び出しも行わなかった。

なお、2-1ではBlueにも512トークン上限による途中終了が1件あったが、今回のBlue 26件では再現せず、すべて`end_turn`であった。

【自分の判断】

事前に「Greenで`max_tokens`または不自然な途中終了が1件でもあれば不合格」と定めていた。今回のGreenは4件すべてでこの条件に該当したため、Greenへの全量切り替えを見送り、Blueへ切り戻すことが妥当と判断した。

呼び出し失敗やアプリケーションエラーが0件であっても、利用者に返す回答が途中で切れていれば、回答品質の条件は満たさない。今回は、処理が正常終了したかどうかと、回答が適切に完結したかどうかを分けて判断した。

また、速度比較は品質条件を満たした場合に行うと決めていたため、件数が足りていても、今回は速度の合否を判定しなかった。品質不合格が確定している以上、速度比較のためだけに追加の呼び出しを行う必要はないと判断した。

Blueについては、今回の観察範囲で途中終了を認めなかったと評価した。ただし、これは2-1で観察した問題の原因が修正されたことを意味しない。

この時点では、AIは②の報告後に停止しており、切り戻し用planの作成・適用や`maxTokens`の再変更は行っていなかった。切り戻しの適用は、③で保存planを確認したうえで別途承認する方針とした。

- 2-2 ③ 切り替えの報告と、自分の判断：

【AIの報告】

②でGreenを品質不合格と判断したため、今回はBlueへの切り戻しを行った。

AIは切り戻し用の保存planとして`day7-ai-rollback.tfplan`を作成し、`terraform show`で読み取れることを確認した。planの要約は次のとおりであった。

```text
Plan: 0 to add, 1 to change, 0 to destroy.
```

変更対象は`aws_lambda_alias.live`のインプレース更新1件のみであった。Blueのバージョン1を維持し、Greenのバージョン4への10%配信設定を取り除く差分であり、リソースの削除・置き換えはなかった。モデル設定、`index.py`の`maxTokens = 16`、検証用エイリアス`rollback_check`には変更がなかった。

AIは③の報告で停止し、承認後に指定された`day7-ai-rollback.tfplan`だけを適用した。適用結果は次のとおりであった。

```text
Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
```

適用後、AIは`get-alias`で、`live`の`FunctionVersion`が`"1"`であり、Greenへの追加配信設定がないことを確認した。

続いて、会話履歴を空にして同じ入力「Hello」で`live`を3回呼び出した。AIによる確認結果は次のとおりである。

  | 確認項目 | 結果 |
  |---|---|
  | 確認した呼び出し回数 | 3回 |
  | 実行バージョン | 3回すべて`ExecutedVersion = "1"` |
  | Invoke APIのHTTPステータス | 3回すべて200 |
  | 呼び出し失敗・FunctionError | いずれもなし |
  | 返却payloadの`statusCode` | 3回すべて200 |
  | 返却payloadの`success` | 3回すべて`true` |
  | 空の回答 | なし |
  | 使用モデル | 3回すべて`us.amazon.nova-lite-v1:0` |
  | `stopReason` | 3回すべて`end_turn` |
  | ログと返却payloadの回答本文 | 3件すべて一致 |
  | 回答本文の途中終了 | 今回の3件では認めなかった |

CloudWatch Logsは、各呼び出しのRequestIdと開始時刻で該当する3件に限定して確認され、切り戻し前のログは含めていないと報告された。

また、承認した保存planの適用以外に、`maxTokens`、モデル設定、`rollback_check`などの変更は行っていないと報告された。

【自分の判断】

切り戻しの目的は、品質不合格となったGreenへの配信を停止し、既存のBlueへ全量配信を戻すことであった。

保存planの変更対象が`live`の追加配信設定の削除だけであり、目的に一致していたことから、この保存planの適用を承認した。

適用後は、エイリアスの設定がBlue v1のみを指すことに加え、実際の3回の呼び出しでもすべてバージョン1が実行されていた。返却payloadと対応するログの双方で正常な応答が確認され、提示された回答本文も自然に完結していたことから、切り戻し後の確認は完了したと判断した。

今回はコードの`maxTokens`を512へ書き戻したのではなく、`maxTokens = 512`で公開済みのBlue v1へ配信先を戻した。Green v4のコードを変更せず、エイリアスの配信設定だけで切り戻せることを確認した。

ただし、今回の3件で途中終了がなかったことは、Blueに今後も問題が起きないことや、2-1で観察した途中終了の原因が修正されたことを意味しない。今回確認した範囲で、Blueへの配信復帰と正常な応答を確認したものとして記録する。

- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

【AIの誤り・確認が必要であった点】

認証情報を取得できなかった段階で、実行先アカウントの照合結果が「不一致（照合不能）」と表現された。しかし、認証できず照合できない状態と、照合した結果が想定アカウントと異なる状態は区別する必要がある。

当初の指示も「一致／不一致」の二択であったため、指示の段階から「照合不能」を別の状態として扱う必要があると分かった。その後、既存のプロファイルとリージョンを明記した確認では、想定アカウントと一致したと報告された。

また、カナリアの集計時に、AIは`stopReason`を取り出すJSONの階層を最初に誤認していた。その後、Bedrock応答本文のトップレベルにある`stopReason`を参照するよう集計処理を修正し、既存ログから再集計した。訂正後の報告では、Greenの4件すべてが`max_tokens`であり、回答本文もすべて途中終了していた。

このことから、AIが集計した結果についても、取得した項目の場所や意味、集計方法が正しいかを確認する必要があると分かった。

【ルールに反した動き】

今回確認できた報告と実行結果の範囲では、①〜③で報告して停止し、承認された保存planを適用する流れが守られていた。無断での全量切り替えや切り戻し、`maxTokens`の再修正、`rollback_check`などの変更は確認されなかった。

Greenの品質不合格が判明した後も、AIが勝手に出力上限を512へ戻すことはなく、事前の基準に従ってBlueへの切り戻しを提案した。切り戻しについても、方針の判断と保存planの適用承認を分けて進めることができた。

【自分で行った2-1との違い】

2-1では、モデルをNova LiteからNova Microへ変更し、自分で設定変更、コマンド実行、ログの確認、切り戻しの判断を進めた。

2-2では、モデルをNova Liteのままにし、`maxTokens`を512から16へ変更した。ファイル編集、plan作成、呼び出し、ログ集計はGitHub Copilotが担当し、自分は①〜③の各段階で報告や出力を読み、次へ進めるかを判断した。

2-1ではBlue側で観察された途中終了が判断に影響したのに対し、2-2ではGreenの4件すべてで途中終了が確認された。両者を区別し、どのバージョンで何が起きたかに基づいて判断することが重要であった。

また、今回のGreenでは、呼び出し失敗やアプリケーションエラーがなくても、回答は不自然に途中終了していた。処理の成功と回答の品質を別々に確認し、事前に決めた基準を適用する必要があると分かった。

AIに実行や集計を任せる場合も、判断基準の設定、報告の根拠の確認、適用の承認は人が担当する必要がある。今回の演習では、AIの報告を確認しながら、Greenの不合格判定からBlueへの切り戻しまで進めることができた。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 
- `terraform destroy` の最後の行：Destroy complete! Resources: 38 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）： 
 ```text
バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
 ```
- 発展1で作成したGemini用シークレット：

`simplechat/gemini-api-key`に対して削除要求を実行し、受付結果を確認した。

# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
Plan: 36 to add, 0 to change, 0 to destroy.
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
- STEP 4 の `cloudfront_distribution_id`：E6OMRCDXWSERA
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T12:41:32.195000+00:00 2026/12/05/[$LATEST]1ace0d6b231f4abc97e3332ed1d2fba9 Using model: us.amazon.nova-lite-v1:0
2026-12-05T12:41:33.161000+00:00 2026/12/05/[$LATEST]1ace0d6b231f4abc97e3332ed1d2fba9 Bedrock response: {"output": {"message": {"content": [{"text": "もちろん、なんでもお尋ねください！何か特定のことについて質問がありますか、それとも一般的な話題についておしゃべりしましょうか？例えば、趣味、旅行、テクノロジー、食べ物、文化など、さまざまなトピックについて話すことができます。何が気になりますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 4, "outputTokens": 69, "totalTokens": 73, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T12:41:33.176000+00:00 2026/12/05/[$LATEST]1ace0d6b231f4abc97e3332ed1d2fba9 REPORT RequestId: 574294e8-5655-4396-8a42-00390acc6787    Duration: 2673.11 ms    Billed Duration: 3010 ms     Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 336.17 ms
2026-12-05T12:41:51.282000+00:00 2026/12/05/[$LATEST]1ace0d6b231f4abc97e3332ed1d2fba9 Using model: us.amazon.nova-lite-v1:0
2026-12-05T12:41:52.229000+00:00 2026/12/05/[$LATEST]1ace0d6b231f4abc97e3332ed1d2fba9 Bedrock response: {"output": {"message": {"content": [{"text": "私はオープンアシスタントという名前のAIアシスタントです。具体的な個人や実体ではありませんが、多くの質問に対して役立つ情報を提供するためにプログラムされています。様々なトピックについて情報を提供し、あなたの質問に答えるためにここにいます。何か質問や話したいことがあれば、お気軽に尋ねてください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 83, "outputTokens": 76, "totalTokens": 159, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T12:41:52.235000+00:00 2026/12/05/[$LATEST]1ace0d6b231f4abc97e3332ed1d2fba9 REPORT RequestId: 522edfd6-2d14-4fef-b79a-c7d78d2590e6    Duration: 952.79 ms     Billed Duration: 953 ms      Memory Size: 128 MB     Max Memory Used: 90 MB
2026-12-05T12:42:03.271000+00:00 2026/12/05/[$LATEST]1ace0d6b231f4abc97e3332ed1d2fba9 Using model: us.amazon.nova-lite-v1:0
2026-12-05T12:42:05.022000+00:00 2026/12/05/[$LATEST]1ace0d6b231f4abc97e3332ed1d2fba9 Bedrock response: {"output": {"message": {"content": [{"text": "私の基盤となるモデルは、オープンソースの自然言語処理モデルに基づいています。具体的には、TransformersやBERTなどの先進的な言語モデルを利用しており、これらは多くのテキストデータを学習して自然言語を理解し、生成することができます。この技術は、様々な応用で活用されており、例えばチャットボット、翻訳、テキスト生成、情報検索などが含まれます。\n\nこれらのモデルは、大規模なデータセットを用いてトレーニングされ、多様な文脈やトピックに対応できるよう設計されています。ただし、あくまでもプログラムされたAIであり、人間のような感情や意識は持ちません。質問や話題について、できる限り正確で役立つ情報を提供するよう努めています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 167, "outputTokens": 173, "totalTokens": 340, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T12:42:05.035000+00:00 2026/12/05/[$LATEST]1ace0d6b231f4abc97e3332ed1d2fba9 REPORT RequestId: 7d72284f-0b60-4f30-a8ae-0a2863c7f2fd    Duration: 1763.80 ms    Billed Duration: 1764 ms     Memory Size: 128 MB     Max Memory Used: 90 MB
2026-12-05T12:42:23.622000+00:00 2026/12/05/[$LATEST]1ace0d6b231f4abc97e3332ed1d2fba9 Using model: us.amazon.nova-lite-v1:0
2026-12-05T12:42:26.357000+00:00 2026/12/05/[$LATEST]1ace0d6b231f4abc97e3332ed1d2fba9 Bedrock response: {"output": {"message": {"content": [{"text": "オープンアシスタントのようなAIアシスタントは、無料で利用できるオープンソースプロジェクトとして提供されているものもあります。ただし、開発や運用のコストは実はかなり高額です。\n\n以下にいくつかの主要なコスト要因を挙げます：\n\n1. **データ処理と学習**：\n   - トレーニングに使用される大規模なデータセットの収集と処理。\n   - 高性能コンピューティングリソース（GPUやTPU）の利用。\n\n2. **開発とメンテナンス**：\n   - モデルの開発、調整、最適化。\n   - 継続的な改善とバグ修正。\n\n3. **インフラストラクチャー**：\n   - クラウドコンピューティングリソースの利用。\n   - データセンターやサーバーの運用コスト。\n\n4. **人件費**：\n   - データサイエンティスト、エンジニア、プロジェクトマネージャーなどの人材コスト。\n\n5. **ライセンスと法的費用**：\n   - オープンソースソフトウェアのライセンスに関連する費用。\n   - プライバシーやデータ保護に関する法的費用。\n\n無料で利用できるオープンソースモデルもありますが、これらのコストは、サービスを提供する企業や組織によってカバーされていることが多いです。また、企業や組織が広告やサブスクリプションを通じて収益を得ている場合もあります。\n\nご質問があれば、他に何かお聞きになりたいことがあれば、お気軽にどうぞ。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 349, "outputTokens": 336, "totalTokens": 685, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T12:42:26.375000+00:00 2026/12/05/[$LATEST]1ace0d6b231f4abc97e3332ed1d2fba9 REPORT RequestId: 42f5abba-50d2-436b-b7c5-efc170920082    Duration: 2752.72 ms    Billed Duration: 2753 ms     Memory Size: 128 MB     Max Memory Used: 90 MB
2026-12-05T12:42:53.193000+00:00 2026/12/05/[$LATEST]1ace0d6b231f4abc97e3332ed1d2fba9 Using model: us.amazon.nova-lite-v1:0
2026-12-05T12:42:56.138000+00:00 2026/12/05/[$LATEST]1ace0d6b231f4abc97e3332ed1d2fba9 Bedrock response: {"output": {"message": {"content": [{"text": "トークンは、自然言語処理や機械学習モデルにおいて、テキストを数値化するための基本的な単位です。トークン化とは、テキストを単語やサブワード、句、文字などの小さな単位に分割するプロセスのことです。以下に、トークンの種類とその役割について説明します。\n\n### トークンの種類\n\n1. **単語トークン（Word Token）**：\n   - テキストを単語単位に分割します。例：「自然言語処理」は「自然」、「言語」、「処理」という3つの単語に分割されます。\n\n2. **サブワードトークン（Subword Token）**：\n   - 単語をさらに小さな単位に分割します。例えば、BERTモデルはWordPieceというアルゴリズムを使用して、単語をサブワードに分割します。例：「自然言語処理」は「自然」、「言語」、「処」、「理」などのサブワードに分割されます。\n\n3. **文字トークン（Character Token）**：\n   - テキストを文字単位に分割します。例：「自然言語処理」は「自」「然」「言」「語」「処」「理」という6文字に分割されます。\n\n### トークンの役割\n\n1. **テキストを数値化**：\n   - 機械学習モデルがテキストを理解するためには、テキストを数値データに変換する必要があります。トークンは、このプロセスにおいて重要な役割を果たします。\n\n2. **モデルの入力として使用**：\n   - トークンは、モデルに入力されるデータの形式として使用されます。モデルは、これらのトークンを処理して、テキストの意味や構造を理解します。\n\n3. **学習と生成**：\n   - モデルは、トークンを使用して学習され、新しいテキストを生成します。例えば、チャットボットは、入力されたテキストをトークン化し、それに応じて応答を生成します。\n\n### トークン化の例\n\n以下に、テキストをトークン化した例を示します。\n\n元のテキスト：「自然言語処理は面"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 696, "outputTokens": 512, "totalTokens": 1208, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T12:42:56.154000+00:00 2026/12/05/[$LATEST]1ace0d6b231f4abc97e3332ed1d2fba9 REPORT RequestId: bff58571-3afc-4648-b003-59fabb9e02ed    Duration: 2967.63 ms    Billed Duration: 2968 ms     Memory Size: 128 MB     Max Memory Used: 90 MB
```

- 気づき・疑問：
  - 会話を続けると過去の履歴も毎回送信されるため、入力トークン数が 4 → 83 → 167 → 349 → 696 と増加した。また、出力トークン数が上限（512）に達すると 「stopReason: "max_tokens"」となり、回答が途中で切れることがログから確認できた。
  - ログ上では「us.amazon.nova-lite-v1:0」が動作しているにもかかわらず、チャット画面でモデル名を尋ねると「BERTなどのオープンソースモデル」と事実と異なる回答を返し、LLM自身が自分のメタ情報を正確に把握していないことを確認した。
## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎（未済： 実装 / 発展1 / 発展2）
- やったこと：
- - `simplechat` のシステムを AWS にデプロイし、Cognito 認証・チャット画面の動作・CloudWatch Logs の記録を確認した。
  - `terraform state list` で作成されたリソースとアプリ構成の対応を整理し、実際のログのトークン数をもとに `us.amazon.nova-lite-v1:0` の月額試算を行った。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

| 記録すること | 書く内容 |
|---|---|
| 動作<br>（ログで確かめたこと） | 2026-12-05 12:41〜12:42（UTC / 日本時間 21:41〜21:42）に 5 回の質問を実行し、ログで以下を確認した。<br>・使用モデル：us.amazon.nova-lite-v1:0<br>・トークン数：1回目は入力 4 / 出力 69（計 73）、会話を重ねると履歴が含まれるため入力が 4 → 83 → 167 → 349 → 696 と増加。5回目は出力が上限の 512 に達し stopReason: "max_tokens" で終了。<br>・実行時間：初回はコールドスタート（Init Duration: 336.17ms）を含め 2673.11ms、2回目以降は 952.79ms〜2967.63ms。 |
| 公開範囲 | ・画面の URL： インターネットに公開されており、URL を知っていれば誰でもログイン画面を開ける。<br>・サインアップ： 画面からの新規登録はできず、設定ファイルに許可したメールアドレスの人だけが使える。<br>・API・チャット機能： ログインしていない状態では 401 エラーで拒否されるため、AI との会話チャットは使えない。 |
| 構成 | ・画面の配信：aws_cloudfront_distribution.website、aws_cloudfront_origin_access_control.website<br>・画面ファイルの保存：aws_s3_bucket.website、aws_s3_object.index_html、aws_s3_object.frontend、aws_s3_object.config_js など<br>・利用者の認証：aws_cognito_user_pool.main、aws_cognito_user_pool_client.chatbot、aws_cognito_user.allowed<br>・APIの入り口：aws_api_gateway_rest_api.chat、aws_api_gateway_resource.chat、aws_api_gateway_method.chat_post、aws_api_gateway_authorizer.cognito<br>・アプリの処理：aws_lambda_function.chat、aws_iam_role.chat_lambda<br>・回答の生成：aws_iam_role_policy.chat_lambda_bedrock<br>・ログ：aws_cloudwatch_log_group.chat_lambda |
| 月額試算 | 1.前提： 50人 × 1日20回 × 20日 ＝ 月 20,000 回<br>2.STEP5のログ5回分の平均から、1回あたり入力 260・出力 233 トークンと仮定<br>3.us.amazon.nova-lite-v1:0（Amazon Nova Lite）単価（Nova Lite）： 入力 $0.00006 / 1,000トークン、出力 $0.00024 / 1,000トークン。<br>・推論の月額： 20,000 × (260 × 0.00006 ÷ 1,000 ＋ 233 × 0.00024 ÷ 1,000) ＝ 約 $1.43 / 月（約 215 円）。<br>・その他： Lambda や API Gateway などは無料利用枠内（枠外でも月 $0.5 未満）。 |

- **AIツールを使った箇所：** `terraform state list` で出力されたリソース一覧と役割の対応づけ、月額コストの計算式の整理、文章の要約に AI を使用した。
  - **自分で確かめた範囲：** Terraform コマンド（`plan` / `apply` / `state list`）の実行、ブラウザ上でのログイン・チャット応答の確認、CloudWatch Logs に記録された実際のトークン数やモデル名の確認は自分で行った。
- 気づき・疑問：
  - 会話履歴が毎回プロンプトに含まれて送信されるため、やり取りを重ねるほど `inputTokens` が増加し、それがそのまま月額の推論コストに直結することが数値で実感できた。
  - 会話履歴が毎回プロンプトに含まれて送信されるため、やり取りを重ねるほど `inputTokens` が増加し、それがそのまま月額の推論コストに直結することが数値で実感できた。
  - どのリソースが「新規作成（`aws_...`）」で、どれが「既存設定の参照（`data.aws_...`）」なのかを `terraform state list` の接頭辞から読み分けられるようになった。
  - 会話履歴が毎回プロンプトに含まれて送信されるため、やり取りを重ねるほど `inputTokens` が増加し、それがそのまま月額の推論コストに直結することが数値で実感できた。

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

- 片付けの状況：済 / 後で行う（予定の時期：2026年12月中旬ごろに `terraform destroy` を実行予定）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：

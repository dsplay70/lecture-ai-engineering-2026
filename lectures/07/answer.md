# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

実行環境：Codespaces ではなく Mac（Apple M4）のローカルで実行した。Terraform 1.17.3、AWS CLI 2.43.3（Homebrew）、Node.js 25.2.1。AWS へのログインは `aws configure sso`（Mac ではブラウザが自動で開くため `--use-device-code` なし）。手順・コマンドは problem.md のとおり。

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
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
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
- STEP 4 の `cloudfront_distribution_id`：`ETLNELDWWSVA3`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T10:15:20.955000+00:00 2026/12/06/[$LATEST]0ffc26a0243142ae8432aeac45f20945 Using model: us.amazon.nova-lite-v1:0
2026-12-06T10:15:21.964000+00:00 2026/12/06/[$LATEST]0ffc26a0243142ae8432aeac45f20945 Bedrock response: {"output": {"message": {"content": [{"text": "昔、ある村に年頃の男の子がいましたが、両親を早くに亡くし、一人で生きていました。ある日、村人に依頼された彼は鬼退治に向かい、鬼たちを退治し、宝を持ち帰りました。帰郷後、村人たちから英雄として迎えられ、幸せに暮らすようになりました。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 11, "outputTokens": 82, "totalTokens": 93, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T10:15:21.976000+00:00 2026/12/06/[$LATEST]0ffc26a0243142ae8432aeac45f20945 REPORT RequestId: f47148d6-af2d-41cb-a9bc-788e2f955fa1	Duration: 2844.83 ms	Billed Duration: 3181 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 335.60 ms
```

- 気づき・疑問：
  - STEP 1 の確認で、自分のアカウントの Bedrock がそのまま使えた（共有の Bedrock への切り替え `Switching to the shared Bedrock role` はログに出ていない）
  - plan の `aws_iam_role_policy.chat_lambda_bedrock` は、操作こそ `InvokeModel` 系の2つに絞られているが、`Resource = "*"` なので権限の上ではどのモデルも呼べる。「指定のモデル以外を使わない」はルールで守っている状態で、本番なら `Resource` をモデルの ARN に絞りたい
  - 「桃太郎の話を3行で」への Nova Lite の回答には、桃も犬・猿・雉も出てこなかった。動作の確認（回答が返る）と回答の品質は別に見る必要がある
  - Mac で実行したところ、Homebrew が古い Command Line Tools（macOS 27 未対応）を理由に止まり、入れ直してから進めた

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装（基礎・実装）
- やったこと：演習の STEP 1〜5 で初回デプロイし、画面・API・ログ・公開範囲を確認して月額を試算した（基礎）。続けて `model_id` を nova-micro に変えて再デプロイし、同じ質問で前後を比べてから元に戻した（実装）。実行環境は演習と同じく Mac のローカル
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**：2026-12-06 10:15:21（UTC）、画面から「桃太郎の話を3行で教えて」を送信。ログの `Using model:` は `us.amazon.nova-lite-v1:0`（自分のアカウントの Bedrock。共有の Bedrock への切り替えなし）。`usage` は入力 11・出力 82 トークン、`stopReason` は `end_turn`。`REPORT` は Duration 2,844.83 ms（課金 3,181 ms）、メモリ 90/128 MB、初回なので Init Duration 335.60 ms（コールドスタート）
  - **公開範囲**：
    - 画面（CloudFront の URL）：URL を知っていれば誰でも開ける（ログイン画面までは表示される。`curl` で 200）。画面ファイルを置いた S3 バケットは一般公開を禁止し、CloudFront 経由（OAC）でだけ読める
    - API（API Gateway の `/chat`）：Cognito のトークンがないと 401（ログインせずに `curl` で POST して `HTTP/2 401`。Lambda は呼ばれず、ログにも出ない）
    - サインアップ：できない。画面に Create Account のタブはなく、`allowed_emails` に書いたアドレス（自分1人）だけが Terraform で利用者として作られる
    - ログインしないとできないこと：質問を送って回答を得ること（＝ Bedrock を呼んで費用を発生させること）
  - **構成**（`terraform state list` から）：
    | 役割 | リソース |
    |---|---|
    | 画面の配信（CDN） | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
    | 画面ファイルの保存 | `aws_s3_bucket.website`（＋ `_policy`・`_public_access_block`・`_cors_configuration`）、`aws_s3_object.index_html`・`config_js`・`frontend["assets/…"]` |
    | 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
    | API の入口 | `aws_api_gateway_rest_api.chatbot`、`_resource.chat`、`_method.chat_post`、`_authorizer.cognito`、`_integration.chat_post`、`_stage.prod`、`_deployment.chatbot`、CORS 用の `options`・`gateway_response` |
    | アプリの処理 | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda` |
    | 回答の生成 | `aws_iam_role_policy.chat_lambda_bedrock`（Bedrock 呼び出しの権限）、Lambda の環境変数 `MODEL_ID` |
    | ログ | `aws_cloudwatch_log_group.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic` |
    - このほか、state を置く S3 バケット（`setup-state-bucket.sh` で作成。Terraform の管理外）
  - **月額試算**（推論のみ。無料利用枠を引く前）：
    - 仮定：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回／月。1 回は STEP 5 の実測（入力 11・出力 82 トークン）で、会話の履歴は持ち越さない
    - 単価：Amazon Nova Lite（米国内のクロスリージョン推論・Standard）入力 $0.06・出力 $0.24 ／ 100 万トークン（講義資料 p.95、AWS の料金ページ［2026-11-25 確認］）
    - 入力 20,000 × 11 = 0.22M トークン → 0.22 × 0.06 = $0.0132
    - 出力 20,000 × 82 = 1.64M トークン → 1.64 × 0.24 = $0.3936
    - 合計 **約 $0.41／月**（1 回あたり約 $0.00002）
    - 前提の注意：会話を続けると、それまでの履歴が毎回入力に入るので、入力は回を追うごとに増える。講義の例（入力 2,000・出力 500 トークン／回）なら $4.80／月で、約 12 倍になる。今回の実測は短い質問1回だけなので、下限に近い見積もり。Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金は含めていない
- AI ツールを使った箇所と、自分で確かめた範囲：Claude Code（Mac のローカル）がコマンドの実行、plan の読み取り、ログの抽出、月額の計算、answer.md の下書きをした。各 apply の前に、plan の要約（件数・変わるリソース）を読んで適用を承認したのと、AWS への SSO ログイン、画面でのログイン・パスワード設定・質問の送信は自分でした
- 気づき・疑問：
  - モデルを安い nova-micro に変えても、「桃太郎」の回答の質は lite と大差なく（どちらも不正確）、推論の費用は約4割下がった。1問で決めるのは早いが、まず安いモデルで試し、足りないときに上げる順番がよさそうだと感じた
  - 講義の「認証のない LLM API は見つかれば使われ、費用が爆発する」という話が、ログインせずに API を呼ぶと 401 で止まり、Lambda も Bedrock も呼ばれない仕組みとして目で確かめられた。画面の URL は誰でも開けても、費用がかかる処理の手前に認証がある
  - Lambda の Bedrock の権限は `Resource = "*"` で、権限の上では高いモデルも呼べる。「指定のモデル以外は使わない」は今はルールで守っているだけなので、本番ならモデルの ARN に絞りたい
  - 予算アラートは「気づく」仕組みで「止める」仕組みではない、という点が意外だった。止めるには、認証・呼び出し回数・同時実行数・生成量の上限を自分で入れる必要がある
  - 疑問：ログインせずに 401 で弾かれた呼び出しにも、API Gateway の料金はかかるのか

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`simplechat/terraform/terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` → `us.amazon.nova-micro-v1:0` に変えた（この1行だけ）。理由：同じ Nova 系でいちばん安いモデルにすると、回答の質・トークン数・応答時間・費用がどう変わるかを、同じ質問で比べられるため。共有の Bedrock でも使えるモデルで、`index.py` のリクエストの形式（Nova の `messages`・`inferenceConfig`）も変えずに済む
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.`。変わるのは `aws_lambda_function.chat` の環境変数だけ（update in-place）。削除・置き換えはなし

```text
  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
      ~ environment {
          ~ variables = {
              ~ "MODEL_ID"                = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
Changes to Outputs:
  ~ model_id                   = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
```

  apply の最後の行：`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`
- 変更の前後の結果（同じ質問での違い）：画面を再読み込みして履歴を空にし、「桃太郎の話を3行で教えて」を送った

  | | 変更前（nova-lite） | 変更後（nova-micro） |
  |---|---|---|
  | 時刻（UTC） | 10:15:21 | 10:20:38 |
  | トークン（入力／出力） | 11 ／ 82 | 11 ／ 91 |
  | Duration（Init Duration） | 2,844.83 ms（335.60 ms） | 2,828.07 ms（352.57 ms） |
  | 単価（入力／出力、100万トークンあたり） | $0.06 ／ $0.24 | $0.035 ／ $0.14 |
  | 月額試算（20,000回、基礎と同じ仮定） | 約 $0.41 | 約 $0.26（入力 0.22M × 0.035 ＋ 出力 1.82M × 0.14） |
  | 回答 | 「昔、ある村に年頃の男の子がいましたが、両親を早くに亡くし…鬼退治に向かい…宝を持ち帰りました」。桃も犬・猿・雉も出てこない | 「大きな桃から霊的な犬、猿、キジが生まれて旅に同行し、悪霊が住む鬼の島を攻略する…」。桃・犬・猿・雉・鬼ヶ島は出るが、「お供が桃から生まれる」「鬼の島を抜け出す」など筋が違う |

  - 費用は約4割下がった。応答時間はほぼ同じだった。ただし両方とも、更新直後の最初の呼び出し（コールドスタート）の1回ずつなので、速さの比較としては弱い
  - 回答はどちらも不正確で、安いほうが悪いとは言えなかった。1問・1回ずつの比較なので、品質の差を言うには質問と回数を増やす必要がある
  - 単価は AWS Price List API（`aws pricing get-products --service-code AmazonBedrock`、us-east-1、On-Demand）で確認（2026-12-06）。Bedrock の料金ページは表を JavaScript で出すため、取得したテキストに数字がなかった
- 戻し方と、戻した結果：`terraform.tfvars` は Git に入っていないので、`model_id` を手で `"us.amazon.nova-lite-v1:0"` に書き戻し、`terraform plan -out=day7.tfplan`（`Plan: 0 to add, 1 to change, 0 to destroy.`、`MODEL_ID` が `nova-micro` → `nova-lite` だけ）を読んでから `terraform apply day7.tfplan`（`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`）。確認：`aws lambda invoke` で Lambda を直接呼ぶと StatusCode 200、ログの `Using model:` が `us.amazon.nova-lite-v1:0`（10:23:35 UTC）。もう一度 `terraform plan` を実行すると `No changes.` で、基礎を終えたときと同じ状態に戻った。適用からログの確認まで1分かからなかった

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

- 片付けの状況：後で行う（予定の時期：2027-02-01 まで。発展1・2を続けて試すため。画面の URL は公開していない。片付けたらこの欄を書き直して push する）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：

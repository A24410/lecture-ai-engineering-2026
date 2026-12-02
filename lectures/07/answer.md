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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E3TAEZJGDTHNOC
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-02T12:47:15.445000+00:00 2026/12/02/[$LATEST]2a7035ac13124540b27bf17738615675 Using model: us.amazon.nova-lite-v1:0
2026-12-02T12:47:16.255000+00:00 2026/12/02/[$LATEST]2a7035ac13124540b27bf17738615675 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできますか？質問や話したいことがありましたら、ぜひ教えてくださいね。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 28, "totalTokens": 35, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T12:47:16.267000+00:00 2026/12/02/[$LATEST]2a7035ac13124540b27bf17738615675 REPORT RequestId: cdcf3333-24e0-46ae-b023-499fa67a86e2    Duration: 2607.90 ms    Billed Duration: 2975 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 366.34 ms
```

- 気づき・疑問：planで差分を確かめてから適用する大切さを学んだ。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1（発展2 は未実施）
- やったこと：基礎を記録し、Nova Micro と Gemini API を一時利用して比較・検証後、Bedrock の Nova Lite に戻した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-02 のログで Amazon Nova Lite、入力 7・出力 28 tokens、Duration 2607.90 ms（Init Duration 366.34 ms）を確認。ログイン前の API は HTTP 401。
  - 公開範囲：画面は CloudFront 経由だが URL はここに記載しない。ログインできるのは `allowed_emails` の利用者のみで、Cognito 認証なしの API 呼び出しは 401、サインアップも不可。
  - 構成：CloudFront が画面を配信し、S3 が画面ファイルを保存。Cognito が認証し、API Gateway が認証済み要求を Lambda に渡す。Lambda が Bedrock の Nova Lite を呼び、CloudWatch Logs に実行ログを保存。Terraform state は別の S3 バケットに保存。
  - 月額試算：月 20,000 回（100 人 × 1 日 10 回 × 20 日）、1 回あたり入力 7・出力 28 tokens と仮定。us-east-1 の Nova Lite 標準料金（入力 $0.00006 / 1K tokens、出力 $0.00024 / 1K tokens）で、20,000 × (7 × 0.00006 + 28 × 0.00024) ÷ 1,000 = **$0.1428（約 $0.14 / 月）**。推論料金のみで、他サービスの料金・無料利用枠・会話履歴による入力増加は含まない（[Amazon Bedrock 料金](https://aws.amazon.com/bedrock/pricing/)）。
- AI ツールを使った箇所と、自分で確かめた範囲：Copilot に plan の確認、モデル変更・復元、結果の整理を依頼。Gemini API にサンプル質問を送信。各 apply 前に plan を確認・承認し、apply 結果、Lambda の応答、CloudWatch Logs、復元後の `No changes` を確認した。
- 気づき・疑問：モデルを変えても同じ質問への応答は似ていたが、文章とトークン数には差が出た。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`terraform.tfvars` の `model_id` を Nova Lite から Nova Micro に一時変更し、モデルによる応答を比較した。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.`。`aws_lambda_function.chat` の環境変数 `MODEL_ID` のみ in-place 更新。戻す plan も 0 add / 1 change / 0 destroy。
- 変更の前後の結果（同じ質問での違い）：`こんにちは` を Lambda に直接送り、両方 HTTP 200。Lite は「質問や話したいことがありましたら…」、Micro は「質問があれば…」と返し、内容は似ていた。ログの usage は Lite が入力 2・出力 29、Micro が入力 2・出力 25 tokens。暖機後 Duration は Lite 637 ms、Micro 510 ms（各 1 回で、参考値）。
- 戻し方と、戻した結果：`model_id` を Nova Lite に戻し、plan を確認して apply。再度 `こんにちは` に HTTP 200 が返り、ログで Nova Lite を確認。復元後の plan は `No changes`。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Google Gemini API、`gemini-3.5-flash-lite`。
- API の仕様（認証・リクエストとレスポンスの形）：HTTPS `POST /v1beta/models/{model}:generateContent`。`x-goog-api-key` ヘッダーで認証し、`contents` に `user` / `model` の発言と `parts[].text` を送る。回答は `candidates[0].content.parts[0].text`、使用量は `usageMetadata` で確認。
- API キーの渡し方：AWS Secrets Manager の `simplechat/gemini-api-key` に保存。Lambda 実行ロールはその secret ARN の `GetSecretValue` のみ許可し、環境変数には ARN だけを設定。Lambda 起動後はメモリにキャッシュし、キー値はコード・Terraform state・ログに出さない。
- 観測した失敗と、その原因・修正の根拠：失敗は観測しなかった。最小 API リクエストは HTTP 200。Google の `generateContent` 仕様に合わせて履歴の `assistant` を `model` に変換し、応答を `candidates[].content.parts[].text` から取り出す実装をローカルの mock テストでも確認。
- 動作の結果（Lambda のログなど）：Lambda 直接呼び出しで HTTP 200。`Using model: gemini-3.5-flash-lite`、桃太郎の回答を確認。ログの usage は入力 9・出力 75・合計 84 tokens、Duration 3292.56 ms（Init Duration 355.76 ms）。
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：`Plan: 0 to add, 2 to change, 0 to destroy.`。Lambda と実行ロールから Gemini 用設定を除去。apply 後の plan は `No changes`、Lambda の応答は HTTP 200、ログのモデルは `us.amazon.nova-lite-v1:0`。

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：エラー 0 件、Green が 3 件以上、`stopReason` が `max_tokens` ではなく回答が完結し、暖機後 Duration が Blue の 2 倍以内なら切り替える。1 つでも満たさない場合は切り戻す。
- 2-1 Green の変更：`simplechat/lambda/index.py` の `maxTokens` を 512 から 16 に変更。
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：alias 化 `3 add, 3 change, 2 destroy`。10% canary `0 add, 2 change, 0 destroy`。全体切り替えは基準未達のため未実施。切り戻し `0 add, 1 change, 0 destroy`。
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：30 回中 version 1 が 26 回、version 2 が 4 回。エラー 0 件。version 1 は `end_turn`、version 2 は4件すべて `max_tokens`（出力16 tokens）。暖機後 Duration の中央値は version 1 が 615 ms、version 2 が 426 ms（Green は初回起動1回を含む）。
- 2-1 切り替えたか、切り戻したか、その理由：Green は回答が途中で切れて基準未達のため、全体切り替えを中止して version 1 に切り戻した。切り戻し後の alias 呼び出し3回はすべて version 1。
- 2-1 切り戻しにかかった時間：Terraform の出力では alias 更新が約 2 秒（全体の壁時計時間は未計測）。
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：AWS CLI で alias を version 2 にした後、plan は `Plan: 0 to add, 1 to change, 0 to destroy`（`function_version = "2" -> "1"`）。Terraform の宣言を正として apply し、実物を version 1 に戻した（壁時計時間 10 秒）。
- 2-2 使った AI と、指示（貼り付け）：Copilot SDK in VS Code に「stable version 1 に対し Nova Micro を Green として 10% canary にし、plan で差分を確認する。判断基準はエラー0、空でない関連する回答、`stopReason=end_turn`、暖機後 Duration が Blue の2倍以内、Green 3件以上。デプロイ前・canary 結果後・全体切り替え前に止まり報告し、私の承認後だけ保存済み plan を apply。destroy/state/force-unlock/AWS設定変更は禁止。異常や不足情報があれば停止」と指示。
- 2-2 ① デプロイの報告と、自分の判断：設定した AWS profile の us-east-1 が対象（アカウント ID は記載しない）。plan は `0 add, 2 change, 0 destroy`。Lambda を Nova Micro の version 4 として発行し、alias `live` の 10% を version 4、安定版 version 1 を 90% にする内容。削除・置き換えなし。plan を確認して適用を承認した。
- 2-2 ② カナリアの状況の報告と、自分の判断：30 回中 version 1 が26回、version 4 が4回。エラー0、全30応答に本文があり、ログの `stopReason` は全件 `end_turn`。日本語の挨拶への関連する回答で、途中切れなし。暖機後 Duration 中央値は version 1 が482.72 ms、version 4 が640.61 ms（version 4 は3件、初回 cold start 1件は2933.44 ms）。Green は Blue の約1.33倍で、基準の2倍以内。基準を満たしたため全体切り替えを提案し、人は切り替えを選択した。
- 2-2 ③ 切り替えの報告と、自分の判断：plan は `0 add, 1 change, 0 destroy`。alias `live` を version 1 から version 4 に変更し、10% routing を削除する内容で、削除・置き換えなし。適用を承認し、apply は `0 added, 1 changed, 0 destroyed`。適用後の alias は version 4、routing はなし。追加の alias 呼び出し3回も全て version 4 で本文あり。その後の切り戻し plan は `0 add, 1 change, 0 destroy`、alias を version 4 から version 1 に戻すだけ。承認後に apply し、alias 更新は約2秒、全体の実時間は10.78秒。確認の3呼び出しは全て version 1。最終 plan は `No changes`。`terraform.tfvars` は Nova Micro のまま、alias は安定版 Nova Lite version 1 を指す。
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：AWS 操作の無断実行やルール違反はなかった。計測時に `/usr/bin/time` が環境になく一度失敗したため、Bash の `time` で再計測した。2-1 は自分で操作し、maxTokens=16 の Green が途中で切れて切り戻した。2-2 は AI に Nova Micro を試させ、結果の要約と plan を各承認点で確認して進めた。今回の基準では品質・応答時間とも合格し、version 4 への切り替えを確認してから version 1 に戻した。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：完了（2026年12月02日）。Terraform 管理の AWS リソース、state 用バケット、発展1の Secrets Manager secret を削除。AWS CLI で secret が見つからないことを確認した。
- `terraform destroy` の最後の行：Destroy complete! Resources: 37 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：削除確認済み（`simplechat-tfstate-<ACCOUNT_ID>-us-east-1`）

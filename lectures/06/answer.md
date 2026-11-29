# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

実行環境：Mac のローカル（`uv sync --frozen`、Python 3.12）。Codespaces ではなく手元で実行した。モデルは既定の `gemini-3.5-flash-lite`。

- STEP 1 のツールの名前：`glossary_search_glossary`（`app.agent --list-tools` では `search_materials`・`make_quiz`・`save_learning_log` の3個）
- STEP 2 の [tool call]：`glossary_search_glossary({'query': '3レベル'})`（モデル応答 2 回）
- STEP 3 の [tool call]：`fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`（モデル応答 2 回）
- STEP 4 の [tool call]：
  - `aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})`
  - `aws_aws___search_documentation({'search_phrase': 'Using versioning in S3 buckets Amazon S3', 'topics': ['general']})`
  - `glossary_search_glossary({'query': 'Amazon S3'})`
  - モデル応答 4 回、入力 15,869 tokens
- 気づき・疑問：
  - aws を足すと、モデルに見えるツールが2個から7個に増えた（`aws_aws___read_documentation`、`aws_aws___search_documentation`、`aws_aws___list_regions`、`aws_aws___get_regional_availability`、`aws_aws___retrieve_skill`）。名前は「サーバー名 `aws`」＋「`_`」＋ツール名で、ツール名自体が `aws___` で始まるので `aws_aws___…` になる
  - STEP 4 では、日本語の検索語の1回目は S3 のメタデータ検索の項目が上位に来て、モデルが英語の検索語で検索し直した。さらに、聞いていない用語集も引いた。ツールが増えると、使わなくてよいツールまで呼ばれ、入力も STEP 2 の約22倍（715 → 15,869 tokens）に増えた
  - fetch の `[tool return]` には、ページ本文ではなく `Documentation Index` という案内が先に入っていた。サーバーが返したものがそのままモデルに渡るので、要約の元が何だったかは `--trace` を見ないと分からない
  - 疑問：外部のサーバーのツールを全部見せると、説明文だけで入力が増え、呼び間違いも増えそう。使うツールだけを絞って見せる方法はあるか

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：

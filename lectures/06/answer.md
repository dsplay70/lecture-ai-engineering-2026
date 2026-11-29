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

- 取り組んだレベル：**基礎**
- やったこと：`app/mcp_server.py` の TODO の下に `server.tool()(tools.get_lecture_summary)` の1行を書き足した
  - `git status` で、変更されたファイルが `app/mcp_server.py` だけであることを確かめた。エージェント側（`app/mcp_servers.json`、`app/mcp_agent.py`）は変えていない
  - `app/mcp_servers.json` は演習の STEP 4 のまま（glossary・fetch・aws の3つ）で実行した
  - 比べるために、書き足す前（`git stash` で一時的に戻した状態）でも同じ質問をした
- 結果：
  - `--list-tools`：ツールが7個から8個になり、`glossary_get_lecture_summary` が増えた。説明文は `app/tools.py` の docstring のまま（「指定した回（1始まりの整数）の講義の要点を返す。『第3回では何を学ぶ？』のように、回の内容や関係を聞かれたときに使う。」）、引数は `{"lecture": {"title": "Lecture", "type": "integer"}}`
  - 「第2回では何を学びますか？」の比較：

| | 書き足す前 | 書き足した後 |
|---|---|---|
| `[tool call]` | `glossary_search_glossary({'query': '第2回'})` | `glossary_get_lecture_summary({'lecture': 2})` |
| `[tool return]` の中身 | 用語集のうち第2回の用語（LoRA など）の定義 | `data/lectures/02.md`（第2回の要点）（題名「ファインチューニングとLoRA」、ねらい） |
| 回答 | LoRA・QLoRA・PEFT の説明だけ | 題名に加え、事前学習とファインチューニングの違い、SFT、PEFT と LoRA、QLoRA、Colab での演習まで挙げた |
| 使用量 | 入力 5,487 / 出力 131 tokens、モデル応答 2 回 | 入力 5,942 / 出力 198 tokens、モデル応答 2 回 |

  - `uv run pytest -q`：35件すべて通過
- 気づき・疑問：
  - **サーバー側の1行だけで、エージェントのふるまいが変わった**。エージェントは起動のたびにサーバーにツールの一覧を問い合わせるので、エージェントのコードにも設定にも手を入れずに、新しいツールが選ばれた。第3回のように `agent.py` に登録し直す必要がない
  - 書き足す前も、モデルは用語集を「第2回」で検索して、それらしく答えていた。用語の定義をつなげた回答なので、SFT や演習の内容が抜けていたが、誤りではないので、回答だけを見ても足りないことに気づきにくい。回の内容を聞かれたら要点を返すツールがある、と説明文で示せたことで、ツールの選び方が変わった
  - 増えた入力は約450 tokens で、ほとんどが返ってきた要点の本文と、増えたツールの説明文の分だと考える。モデル応答の回数は変わらなかった
  - 疑問：同じサーバーを複数のエージェントが使うとき、ツールを足すと、意図しないエージェントでも呼ばれるようになる。エージェントごとに、使うツールを絞る（またはサーバー側で版を分ける）のはどうするのがよいか
  - 各条件1回だけの実行。モデルが毎回 `get_lecture_summary` を選ぶかは確かめていない
- AIツールの利用：実行と、この文章の下書きに Claude Code を使った。ツール呼び出しと使用量は、手元で実行した `--trace` の表示から取った

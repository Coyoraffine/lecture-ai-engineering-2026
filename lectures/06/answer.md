# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：
  - AWS のサーバーを足すと、ツールは 2個から 7個になった。AWS のツールは、サーバー側の名前が `aws___search_documentation` のように `aws___` で始まっている。設定ファイルのサーバー名 `aws_` がその前に付くので、`aws_aws___search_documentation` という名前になった。
  - STEP 3 で fetch が返した本文は、「Fetch the complete documentation index at: …」という案内の文で始まっていた。モデルはこの文には触れず、ページの内容を3行にまとめた。
  - 疑問：取得したページに「次はこの URL を取得せよ」のような文があったとき、モデルが従うかどうかは何で決まるのか。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` の TODO の行の下に、`server.tool()(tools.get_lecture_summary)` を1行足した。`app/mcp_servers.json` と `app/mcp_agent.py` は演習の STEP 4 のままで、変えていない。
- 結果：
  - `--list-tools` のツールが 7個から 8個になり、`glossary_get_lecture_summary` が増えた。
  - 「第2回では何を学びますか？」と質問すると、`[tool call] glossary_get_lecture_summary({'lecture': 2})` が出た。回答は、返ってきた第2回の要点（ファインチューニングと LoRA）をもとにしていた。
  - `uv run pytest -q` は 21 passed だった。
- 気づき・疑問：
  - 足したのはサーバー側の1行だけで、引数の説明は書き足していない。それでもモデルは `{'lecture': 2}` と整数で渡した。`app/tools.py` の関数の型ヒント（`lecture: int`）と docstring が、そのままツールの説明になっている。
  - ツールが増えると、入力トークン数も増えた。STEP 2 と同じ質問を、ツールが 8個の状態でもう一度実行した。呼ばれたツールと引数は同じで、入力は 715 トークンから 5,547 トークンになった。使わないサーバーのツールも、つないであるだけで毎回の入力に入る。
  - 疑問：ツールが何十個にもなったとき、モデルは正しいツールを選び続けられるのか。

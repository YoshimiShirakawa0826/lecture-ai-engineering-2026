# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  - aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
  - aws_aws___search_documentation({'search_phrase': 'Using versioning Amazon S3 developer guide', 'topics': ['general']})
- 気づき・疑問：質問の内容に応じて、エージェントが用語集・Web取得・AWS検索の別々のツールを選んでいました。MCP サーバー名がツール名の先頭に付くので、どのサーバーのツールか分かります。エージェント側を変えずにツールを追加できるのは、起動時にサーバーが公開するツール一覧を取得してモデルに渡すためです。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` の TODO の下に `server.tool()(tools.get_lecture_summary)` を追加しました。`app/mcp_agent.py` と `app/mcp_servers.json` は変更していません。
- 結果：ツール一覧に `glossary_get_lecture_summary` が追加されました。「第2回では何を学びますか？」では `glossary_get_lecture_summary({'lecture': 2})` が呼び出され、第2回の要点が返りました。`uv run pytest -q` は 21 件すべて成功しました。
- 気づき・疑問：既存の関数を MCP サーバーに登録するだけで、その関数の説明と型ヒントからツールの情報がモデルに渡り、引数 `lecture` に回数を指定して呼び出せました。

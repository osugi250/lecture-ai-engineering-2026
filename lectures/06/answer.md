# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
- 気づき・疑問：設定ファイルに数行書き足すだけで、モデルが使えるツールが増えた。サーバー側が書いた説明文がそのままモデルに渡り、ツールが増えるほど入力トークンも増える（STEP 4の実行では11,153トークン）。外部サーバーでは、モデルが検索語を日本語から英語に言い換えて検索し直す場面もあった

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと：app/mcp_server.pyに server.tool()(tools.get_lecture_summary) の1行を書き足し、用語集サーバーが公開するツールを2つにした。
- 結果：--list-toolsでモデルに見えるツールが7個から8個になり、glossary_get_lecture_summaryが増えた。「第2回では何を学びますか？」では glossary_get_lecture_summary({'lecture': 2}) が呼ばれ、第2回の要点を使って答えた。
- 気づき・疑問：エージェントは起動するたびにサーバーへツールの一覧を問い合わせるので、サーバー側の変更だけで、使う側を変えなくても新しいツールが届いた。

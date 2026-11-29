# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：[glossary_search_glossary]
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'}) aws_aws___search_documentation({'search_phrase': 'Using versioning Amazon S3', 'topics': ['general']})
- 気づき・疑問：意外と簡単にMCPサーバーを使えることを知った。裏で動いているサーバーがどのように動いているのかが気になった。
## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：mcp_server.pyを編集し、get_lecture_summaryをサーバーに追加した。
- 結果：エージェントがget_lecture_summaryを利用できるようになった。
- 気づき・疑問：たった1行追加するだけでサーバーに機能を追加できることは凄いことだと感じた。

# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：[glossary_search_glossary]
- STEP 2 の [tool call]：[tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets'})
-気づき・疑問：MCPを通じて、STEP 2では講座専用の用語集を検索し、STEP 3では指定したWebページの情報を取得できることが分かった。STEP 4ではAWSの公式ドキュメントを日本語と英語で2回検索しており、AIが必要に応じて同じツールを複数回呼び出せる点が興味深かった。最初の検索結果が不十分だったため再検索したのか、より多くの情報を集めるためだったのかが気になった。また、--traceでツールの呼び出しや取得結果を確認できる点も理解できた。

## 宿題

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py`に`get_lecture_summary`を追加し、MCPツールとして公開した。
- 結果：ツール数が7個から8個に増加し、以下のツールが正常に呼び出されることを確認した。

  `[tool call]   glossary_get_lecture_summary({'lecture': 2})`

- 気づき・疑問：エージェント側のコードを変更しなくても、MCPサーバーにツールを追加するだけで利用できることが分かった。また、AIはどのように質問の意図を理解し、`get_lecture_summary`を使うべきだと判断しているのか疑問に思った。
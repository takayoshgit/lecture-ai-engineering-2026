# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：[glossary_search_glossary]
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
aws_aws___search_documentation({'search_phrase': 'Using versioning in S3 buckets', 'topics': ['general']})
- 気づき・疑問：
MCPを利用することで、ローカルの用語集、Webページの取得、AWSの公式ドキュメント検索など、異なる機能を共通の仕組みでエージェントから利用できることが、実際に理解できた。一方で、利用可能なツールが増えた場合に、ツールをどのように選択するのか基準があるのかや、入力トークン数、応答時間にどの程度影響があるのかが気になった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
app/mcp_server.py に server.tool()(tools.get_lecture_summary) を追加し、講義の要点を取得するツールをMCPサーバーに公開した。
- 結果：
ツール一覧に glossary_get_lecture_summary が追加され、モデルが利用できるツールが合計8個になった。
「第2回では何を学びますか？」という質問に対して、glossary_get_lecture_summary({'lecture': 2}) が呼び出され、第2回の講義内容に基づく回答が生成された。
- 気づき・疑問：
MCPを利用することで、エージェント側のコードや設定を変更することなく、サーバー側の変更だけで利用可能なツールが増やすことができることが分かった。ツールの説明や引数の情報がモデルに渡されることで、質問に応じたツールの選択が可能になると理解した。
同じ質問を2回実行したところ、同じツールと引数が選択されたが、出力トークン数や回答の詳細度には違いが見られた。
今後、ツールの数が増えたり、類似した機能を持つツールが複数存在したりする場合に、挙動がどうなるか確認をしたい。
# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
 glossary_search_glossary({'query': 'MCP'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
aws_aws___search_documentation({'search_phrase': 'What is S3 Versioning'})
- 気づき・疑問：ツールをMCPサーバーに分離することで、エージェント本体を変えずに機能を拡張できる点が便利だと実感

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：演習で使った用語集のMCPサーバーに、新しいツール get_lecture_summary を追加公開した。具体的には、サーバー側の app/mcp_server.py を開き、ファイルの最後に server.tool()(tools.get_lecture_summary) を1行書き足して保存した。その後、エージェント側のコードや設定は一切変更せずに、コマンドを実行して動作確認を行った。
- 結果：uv run python -m app.mcp_agent --list-tools を実行したところ、モデルに見えているツールが「2個」に増え、新たに [glossary_get_lecture_summary] が追加されたことを確認できた。

uv run python -m app.mcp_agent --trace "第2回では何を学びますか？" を実行したところ、--- trace --- に [tool call] glossary_get_lecture_summary({'lecture': 2}) が表示され、追加したツールが実際に呼び出されて第2回の講義の要点を含んだ回答が生成された。
uv run pytest -q を実行し、すべてのテストが通ることを確認した。
- 気づき・疑問：エージェント（クライアント）側のファイルには一切触れず、サーバー側のファイルを1行書き換えただけで、新しいツールがエージェントから利用可能になることを実体験できた。エージェントは起動時にMCPサーバーから動的にツール一覧を受け取る仕組みになっているため、ツールをサーバー側に切り離すことで「修正が1箇所で済む」「他の開発者やエージェントと分担・共有できる」という、MCPの設計の強力なメリットを実感した。

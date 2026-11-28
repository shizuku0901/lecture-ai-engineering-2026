# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：[glossary_search_glossary]
- STEP 2 の [tool call]：glossary_search_glossary({'query': '３レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
- 気づき・疑問：robots txtで制限されているページが、--ignore-robots-txtをつけると取得できてしまうのはなぜか？どういう用途で使われるものなのか？

## 宿題


- 取り組んだレベル：発展
- やったこと：普段使っているClaude CodeのMCPサーバーの設定方法を調べた
- 結果：
以下のコマンドを打つことでも、追加できることを知った。
```bash
claude mcp add --transport http example https://mcp.example.com/mcp
```
起動コマンドが、Claude codeはnpxが使われているが、app/mcp_server.jsonでは、uvもしくはuvxが使われている。このことから、Claude codeではNote.jsが使われ、app/mcp_server.jsonではPythonが使われている。また、外部サーバーに接続する際に、typeがClaude codeでは指定されている。
- 気づき・疑問：
なぜClaude codeでは、pythonではなく、note.jsが使われているのか？
--> Claude Code本体がTypeScriptで作られている。
なぜClaude CodeはType Scriptのほうが向いているのか？
--> 並行処理が得意である。MCPなどの公式SDKがnpmにそろっている。どんな端末（Windows, Mac, Linax）でも配布ができる。
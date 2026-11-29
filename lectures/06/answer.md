# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：`glossary_search_glossary`

- STEP 2 の [tool call]：
[tool call]   glossary_search_glossary({'query': '3レベル'})

- STEP 3 の [tool call]：
[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：

[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})

[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets'})

- 気づき・疑問：

従来のエージェントでは search_materials、MCP対応エージェントでは glossary_search_glossary が表示され、どちらもツールの名前・説明文・引数を確認できた。接続先の設定を追加すると、利用できるツールは1個から2個、さらに7個に増えた。

起動ログから、用語集とfetchはCodespaces内でコマンドにより起動し、AWS KnowledgeはURLで外部のサーバーに接続する違いを確認した。また、STEP 4では日本語の検索語に続いて英語の検索語で検索しており、同じ質問に対してツールが2回呼ばれる様子を確認できた。最終回答だけでなく、traceでツール名・引数・戻り値を確認することが、動作の把握に重要であると理解した。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展

- やったこと：

VS Codeを対象に、公式ドキュメントでMCPサーバーの設定方法を調査し、演習の app/mcp_servers.json と比較した。調査項目は、設定ファイルの名前と置き場所、コマンドで起動する書き方、URLで接続する書き方、設定が適用される範囲の4点である。

調査日は2026年11月29日である。VS Code内でCopilotを使う場合の現在推奨される設定形式を中心に調査し、従来のエディター管理形式との違いも確認した。

- 結果：

1．演習の設定との比較

| 比較項目 | 演習の設定 | VS CodeのCopilot用設定 |
| --- | --- | --- |
| プロジェクト内の設定場所 | `app/mcp_servers.json` | ワークスペース直下の `.mcp.json` |
| サーバーをまとめるキー | `mcpServers` | `mcpServers` |
| コマンドで起動する設定 | `command` と `args` | `type: "stdio"`、`command`、`args` |
| URLで接続する設定 | AWS KnowledgeのURLを接続先に使用 | `type: "http"` と `url` |
| 設定の適用範囲 | 講義用エージェントが読み込む接続先設定 | ワークスペース用とユーザー用を使い分ける |

VS Codeのユーザー用設定は $COPILOT_HOME/mcp-config.json に保存する。`COPILOT_HOME` が未設定の場合は ~/.copilot/mcp-config.json である。ワークスペース用はそのプロジェクトで、ユーザー用は同じ実行ホスト上の複数のワークスペースで利用する。

2．演習で使ったサーバーを当てはめた設定例

  コマンドで起動する例にはfetch、URLで接続する例にはAWS Knowledgeを用いた。VS CodeのCopilot用 `.mcp.json` に記述する比較用の例は、以下のとおりである。

  ```json
  {
    "mcpServers": {
      "fetch": {
        "type": "stdio",
        "command": "uvx",
        "args": [
          "mcp-server-fetch==2026.11.11",
          "--no-readability-js"
        ],
        "tools": ["*"]
      },
      "aws": {
        "type": "http",
        "url": "https://knowledge-mcp.global.api.aws",
        "tools": ["*"]
      }
    }
  }
  ```

  `command` と `args`、およびAWS Knowledgeの接続先URLは、演習で使用したものを採用した。`type` は接続方式を表し、`tools: ["*"]` はサーバーが公開する全ツールを利用対象にする指定である。設定例は[公式資料1](https://code.visualstudio.com/docs/agents/reference/mcp-configuration)の形式に基づいて作成した。

  3．従来形式と実行環境に関する注意点

  従来のVS Codeのエディター管理形式では、ワークスペースの `.vscode/mcp.json` やユーザープロファイルの `mcp.json` を使用し、先頭のキーは `servers` である。調査日時点の公式資料では、新しいCopilot設定にはネイティブ形式を使うよう案内されている。そのため、VS Codeの設定形式を一律に `servers` と説明することは適切ではない。[公式資料1](https://code.visualstudio.com/docs/agents/reference/mcp-configuration)・[公式資料4](https://code.visualstudio.com/docs/agent-customization/migrate-customizations)

  また、Codespacesなどのリモート環境では、サーバーを起動する環境に `uvx` などの実行コマンドが必要である。ユーザー用設定もエージェントの実行ホスト側のものを確認する必要があり、手元のPCの設定が別ホストへ自動的に転送されるわけではない。[公式資料3](https://code.visualstudio.com/docs/agents/run/manage-mcp-servers)

- 気づき・疑問：

今回の比較から、MCPを利用するソフトウェア間で、接続先を指定する項目には共通点があっても、設定ファイルの保存場所や記述形式まで同じとは限らないことに気づいた。`command`、`args`、`url` が共通していることだけで判断せず、どのソフトウェアが、どの設定ファイルを読み込むのかまで確認する必要があると理解した。

設定の適用範囲については、講義用の用語集のように特定のプロジェクトで使うサーバーと、複数の作業で使う汎用的なサーバーを区別し、ワークスペース用とユーザー用を使い分けると管理しやすいと考えた。一方、両方に同じ名前のサーバーを設定した場合にどちらが優先されるのか、意図した設定が読み込まれているかをどのように確認するのかという疑問が生じた。

また、コマンドで起動するサーバーでは、設定内容に加えて実行場所も重要である。Codespaces内で動かす場合は、その環境でuvxなどを実行できる必要があり、手元のPCで動作する設定をコピーしても、同じように使えるとは限らない。環境を移す際には、必要なコマンドやファイルの場所、作業ディレクトリを確認し、設定と実行環境を合わせて記録することが再現性につながると考えた。

参照した公式ドキュメント（2026年11月29日調査）

1. [MCP configuration reference](https://code.visualstudio.com/docs/agents/reference/mcp-configuration)
2. [Add and use MCP servers in VS Code](https://code.visualstudio.com/docs/agent-customization/mcp-servers)
3. [Manage and troubleshoot MCP servers](https://code.visualstudio.com/docs/agents/run/manage-mcp-servers)
4. [Migrate customizations to the Copilot harness in VS Code](https://code.visualstudio.com/docs/agent-customization/migrate-customizations)



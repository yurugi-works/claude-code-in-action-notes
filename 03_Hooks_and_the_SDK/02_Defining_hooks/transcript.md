# Defining Hooks - Transcript

**1. サンプルプロジェクトの準備 (Preparing the Sample Project)**
> To get a better idea of how hooks work, we're going to take a look at a new sample project. Attached to this lecture is a file called queries.zip. I'd encourage you to download this project and open your code editor inside of it. Once you've got your editor open, at your terminal, run `npm run setup`. This is going to install a couple of dependencies and get a couple of hooks ready for use.
>
> (Hooksがどのように動作するかをよりよく理解するために、新しいサンプルプロジェクトを見ていきましょう。この講義には `queries.zip` というファイルが添付されています。このプロジェクトをダウンロードして、コードエディタで開いてみることをお勧めします。エディタが開いたら、ターミナルで `npm run setup` を実行してください。これにより、いくつかの依存関係がインストールされ、いくつかのHooksを使用する準備が整います。)

**2. 目標: .envファイルの保護 (Goal: Protecting the .env File)**
> To better understand hooks, we're going to make our own inside of this project. So here's what I want our hook to do. Inside the root directory of our project is a file called `.env`. This file contains some sensitive information, and out of an abundance of caution, I want to completely prevent Claude from ever reading this file directly.
>
> (Hooksをより深く理解するために、このプロジェクト内で独自のHooksを作成してみましょう。そこで、私たちのHookにやらせたいことは次のとおりです。プロジェクトのルートディレクトリに `.env` というファイルがあります。このファイルには機密情報が含まれており、万全を期すために、Claudeがこのファイルを直接読み込むことを完全に防ぎたいと考えています。)

**3. ステップ1: Hookタイプの決定 (Step 1: Deciding on Hook Type)**
> Let me show you a couple of diagrams to help you understand how we're going to put this hook together. Step one is to decide on whether we need a pre-tool use or a post-tool use hook. In this scenario, we want to prevent Claude from ever reading a particular file. If we make a post-tool use block, then we will have executed our hook or run our command after Claude already read the file. So in this case, we definitely need a pre-tool use hook to make sure that we can prevent the read operation from occurring.
>
> (このHookをどのように組み立てるかを理解するために、いくつかの図をお見せしましょう。ステップ1は、Pre-tool use hook（実行前フック）が必要か、Post-tool use hook（実行後フック）が必要かを決定することです。このシナリオでは、Claudeが特定のファイルを読み込むのを完全に防ぎたいと考えています。もしPost-tool useブロックを作成した場合、Claudeがすでにファイルを読み込んだ後にHookやコマンドを実行することになります。したがって、この場合は、読み込み操作が発生するのを確実に防ぐために、間違いなくPre-tool use hookが必要です。)

**4. ステップ2: 監視対象ツールの決定 (Step 2: Deciding Which Tools to Watch)**
> The next thing we need to do is decide exactly which kind of tool calls we want to watch for. I've got a list of all the different current tool names on the right-hand side of this diagram. Now, memorizing all the different tool names that are included inside of Claude Code can be really challenging, especially since you can add your own custom tools through the use of MCP servers. Let me show you a little trick you can use here. If I go back over and open up Claude Code, I can directly ask Claude for a bullet point list of all the different tool names that it has access to right now. Out of all these different tools, there are two that can be used to very easily read the contents of a file.
> - The read tool: This tool can directly read the contents of a file.
> - The grep tool: Grep can search the contents of a file.
> So, we really want to watch for tool calls for the read tool and the grep tool.
>
> (次にすべきことは、どの種類のツール呼び出しを監視したいかを正確に決定することです。この図の右側に、現在のすべての異なるツール名のリストがあります。さて、Claude Codeに含まれるすべての異なるツール名を暗記するのは本当に大変です。特に、MCPサーバーを使用して独自のカスタムツールを追加できるためなおさらです。ここで使えるちょっとしたコツをお教えしましょう。Claude Codeに戻って開くと、現在アクセスできるすべての異なるツール名の箇条書きリストをClaudeに直接尋ねることができます。これらすべての異なるツールの中で、ファイルの内容を非常に簡単に読み取るために使用できるものが2つあります。
> - `read` ツール: このツールはファイルの内容を直接読み取ることができます。
> - `grep` ツール: Grepはファイルの内容を検索できます。
> つまり、`read` ツールと `grep` ツールの呼び出しを監視したいのです。)

**5. ステップ3: コマンドの作成 (Step 3: Writing the Command)**
> Next up, we need to write out a command that is going to receive some information about the tool call that Claude wants to make. Here's how that part works: we're going to write out a command. Claude is going to automatically execute it, and then on standard in to that process, Claude is going to feed in some tool call data as JSON. I've got an example of some tool call data on the top right-hand side. So it's going to be a big JSON object that has some information about the tool name and the input to that tool. In this case, the tool name is `read`. So Claude is trying to call the `read` tool, and it might be trying to read specifically a file path pointing to that `.env` file. And again, that's the file that we want to prevent a read operation from occurring. So then, inside of our program or our command, we need to receive this information through standard in, parse that JSON, and then read the tool name, the tool input arguments, and so on, and decide what we want to do with this tool call.
>
> (次に、Claudeが行おうとしているツール呼び出しに関する情報を受け取るコマンドを記述する必要があります。その仕組みはこうです。コマンドを記述します。Claudeはそれを自動的に実行し、そのプロセスへの標準入力（Standard In）として、いくつかのツール呼び出しデータをJSON形式で送り込みます。右上にツール呼び出しデータの例があります。これは、ツール名とそのツールへの入力に関する情報を持つ大きなJSONオブジェクトになります。この場合、ツール名は `read` です。つまり、Claudeは `read` ツールを呼び出そうとしており、具体的には `.env` ファイルを指すファイルパスを読み取ろうとしている可能性があります。繰り返しになりますが、これこそが読み取り操作の発生を防ぎたいファイルです。したがって、プログラムまたはコマンド内で、標準入力を通じてこの情報を受け取り、そのJSONを解析し、ツール名やツール入力引数などを読み取って、このツール呼び出しに対して何をしたいかを決定する必要があります。)

**6. ステップ4: 終了コードによる制御 (Step 4: Controlling via Exit Codes)**
> Then on to step four. In step four, after our command receives that proposed tool call data, we're then going to exit, and our exit code is going to provide a signal back to Claude Code. An exit code of zero means everything is okay and we want to allow this tool call to occur. An exit code of two, however, is a sign to Claude Code that we want to block this tool call. This specifically only applies to pre-tool use hooks, because remember, only in a pre-tool use hook can we actually block a tool call. If we exit with a code of two, then any standard error logs that we generated inside of our command during that time will also be sent as feedback to Claude. So we can both deny the tool call and give Claude a reason at the same time as well.
>
> (そしてステップ4へ。ステップ4では、コマンドがその提案されたツール呼び出しデータを受け取った後、終了（exit）します。その終了コード（Exit Code）がClaude Codeへのシグナルとなります。終了コードが `0` の場合、すべて問題なく、このツール呼び出しの発生を許可することを意味します。しかし、終了コードが `2` の場合は、このツール呼び出しをブロックしたいというClaude Codeへの合図です。これは具体的にはPre-tool use hookにのみ適用されます。なぜなら、実際にツール呼び出しをブロックできるのはPre-tool use hookだけだということを思い出してください。コード `2` で終了した場合、その間にコマンド内で生成した標準エラーログ（Standard Error logs）もフィードバックとしてClaudeに送信されます。つまり、ツール呼び出しを拒否すると同時に、Claudeにその理由を伝えることもできるのです。)

**7. まとめ (Conclusion)**
> So that's the entire process. And I know, once again, there's a lot of stuff going on here. So let's go through this entire process of wiring everything up needed for this hook inside of our project to understand how all these steps come together.
>
> (以上が全体のプロセスです。またしても、ここでは多くのことが起こっているのは承知しています。そこで、これらすべてのステップがどのように組み合わさるのかを理解するために、プロジェクト内でこのHookに必要なすべてを接続するプロセス全体を見ていきましょう。)
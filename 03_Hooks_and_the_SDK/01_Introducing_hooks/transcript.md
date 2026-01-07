# Introducing Hooks - Transcript

**1. Hooksの概要 (Overview of Hooks)**
> In this video, we are going to take a look at hooks. These allow you to run commands before or after Claude attempts to run a tool. Hooks can be used to implement really interesting and very useful functionality. For example, after Claude decides to write a file, you can automatically run a code formatter on the created file. Or you can run tests after a file is edited, or you can block Claude from reading particular files. The possibilities are really endless, and I've got a couple of good examples lined up to show you to give you some ideas of how you might use hooks on your particular project.
>
> (この動画では、Hooks（フック）について見ていきます。Hooksを使うと、Claudeがツールを実行しようとする「前」や「後」にコマンドを実行できるようになります。これは非常に興味深く、役立つ機能を実装するために使えます。例えば、Claudeがファイルを書き込んだ後に、自動的にコードフォーマッターを実行して整形したり、ファイル編集後に自動でテストを走らせたり、あるいはClaudeが特定のファイルを読み込むのをブロックしたりできます。可能性は無限大です。ご自身のプロジェクトでどう活用できるかのヒントになるよう、いくつか良い例をお見せします。)

**2. Hooksの仕組み (How Hooks Work)**
> First, however, let me help you understand exactly how hooks work. As a reminder, when you ask Claude Code something, your query is sent off to the Claude model along with some tool definitions. The Claude model might then decide to run a tool by providing a carefully formatted response. At that point, it is up to Claude Code to run the requested tool—maybe, in this case, to read a file—and then respond with the result of that tool call. Now, hooks give us the ability to execute code just before or just after the tool execution. Hooks that run before a tool are referred to as pre-tool use hooks because they run before the tool. Hooks that run after the tool are referred to as post-tool use for the same reason.
>
> (まずは、Hooksが具体的にどう動くのかを理解しましょう。復習になりますが、Claude Codeに何か頼むとき、クエリはツールの定義と一緒にClaudeモデルに送られます。Claudeモデルは、特定のフォーマットで応答することで「ツールを使おう」と判断します。その時点で、要求されたツール（例えばファイルの読み込みなど）を実行し、その結果を返すのはClaude Code側の役割です。ここでHooksの出番です。Hooksはツールの実行「直前」または「直後」にコードを実行できるようにしてくれます。実行前に動くものは「Pre-tool use hooks（実行前フック）」、実行後に動くものは「Post-tool use hooks（実行後フック）」と呼ばれます。)

**3. 設定と定義 (Configuration and Definition)**
> To define hooks, we add configuration to the Claude settings file. Remember that there are several different settings files: one for global use across all projects on your machine, one for your particular project that gets shared with other engineers, and one for just you on a particular project. You can add hooks either by writing them out by hand inside this file or by using the built-in `/hooks` command inside of Claude Code itself. The configuration itself looks like what you see on the right-hand side of the screen. Let me walk you through this example file just to give you a better idea of what's going on.
>
> (Hooksを定義するには、設定ファイルに記述を追加します。設定ファイルにはいくつか種類がありましたね。全プロジェクトに適用されるグローバル設定、チームで共有するプロジェクト設定、そして自分個人のための設定（`settings.local.json`）です。設定ファイルに手書きで追加することもできますし、Claude Code内で `/hooks` コマンドを使って追加することもできます。設定内容は画面右側のような形になります。何が起きているか理解するために、この例を見てみましょう。)

**4. 設定ファイルの構造 (Structure of Configuration)**
> So first, notice that there are two distinct sections inside this file. One section lists out all the commands that should be executed before a tool use. Remember, those are referred to as pre-tool use hooks. The other section lists out all the different commands that should be executed after a tool use. And again, those are post-tool use hooks. In each of these sections, we provide a matcher. This indicates which tool use types we are looking for. So in this case, I want to find uses of the read tool. Whenever Claude Code attempts to read a file, I want to run the command you see listed there. Likewise, inside the post-tool use section, after use of the write, edit, or multi-edit tools, there's a different command that I want to run.
>
> (まず、ファイル内に2つの明確なセクションがあることに注目してください。1つはツール使用「前」に実行されるコマンドのリストです（Pre-tool use hooks）。もう1つはツール使用「後」に実行されるコマンドのリストです（Post-tool use hooks）。各セクションには `matcher`（マッチャー）があります。これは「どの種類のツールに反応するか」を指定するものです。この例では `read` ツール（読み込み）を指定しています。つまり、Claudeがファイルを読もうとするたびに、リストにあるコマンドを実行したいわけです。同様に、`write`（書き込み）、`edit`（編集）、`multi-edit`（複数編集）の後には別のコマンドを実行するように指定されています。)

**5. Hooksの目的と機能 (Purpose and Functionality)**
> Now here's the important part. Here's what hooks are really intended to do. Those commands you saw will be given details about the tool call that Claude wants to run. In the case of a pre-tool use hook, you can inspect what Claude wants to do, and if for any reason you don't want to allow it, you can block the tool use operation and send an error message back to Claude. In the case of a post-tool use hook, the tool call has already occurred, so it's too late to block it. But you can do some follow-up operation based upon the tool call, like maybe format a file that was just edited. You can also provide some message back to Claude about that tool use.
>
> (ここからが重要です。Hooksの真の目的です。指定したコマンドには、Claudeが実行しようとしているツールの詳細情報が渡されます。実行前フック（Pre-tool）の場合、Claudeがやろうとしていることを検査し、もし許可したくない場合は、操作を「ブロック」してClaudeにエラーメッセージを返すことができます。実行後フック（Post-tool）の場合、すでにツールは実行されてしまっているのでブロックはできません。しかし、実行内容に基づいて「事後処理」（編集後のファイル整形など）を行ったり、その結果についてClaudeにメッセージを送ったりすることができます。)

**6. 実践的な例とまとめ (Practical Examples & Wrap-up)**
> For example, you might decide to run a separate program to check the code quality of the edit, or maybe do a type check and then provide that feedback back to Claude. Claude might then take that feedback and make an update to the file that it just wrote to. If you're still confused about hooks or what they are intended to do, that is absolutely okay. Wrapping your head around hooks can be really challenging. Come back in a moment and work on a sample project with hooks.
>
> (例えば、別のプログラムを走らせてコード品質をチェックしたり、型チェックを行ってその結果をClaudeにフィードバックしたりできます。そうすれば、Claudeはそのフィードバックを受け取って、今書いたファイルを修正するといった動きが可能になります。もしHooksやその目的がまだピンと来ていなくても、全く問題ありません。Hooksの概念をつかむのは結構難しいものです。少し時間を置いて戻ってきて、Hooksを使ったサンプルプロジェクトを一緒にやってみましょう。)

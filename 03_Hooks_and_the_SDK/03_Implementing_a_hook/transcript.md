# 03. Implementing a hook

> Let's put together our custom hook. Remember, the entire goal here is to prevent Claude from ever reading the contents of the `.env` file.
(カスタムフックを一緒に組み立てていきましょう。ここでの最終的な目標は、Claudeが `.env` ファイルの中身を読み取れないようにすることです。)

> In the last video, we discussed many of the different configuration options we'll need to set, so in this video, we're going to be mostly focused on the implementation.
(前回の動画では、設定が必要な様々なオプションについて話し合いましたので、今回の動画では主に「実装」の部分に焦点を当てていきます。)

> To get started, inside the `.claude` directory, I'm going to open up the `settings.local.json` file. Remember, inside of here, we have a list of pre-tool use hooks and post-tool use hooks. As we discussed a moment ago, we want to make a pre-tool use hook so that we can prevent Claude from ever reading the contents of that particular file.
(まず始めに、`.claude` ディレクトリの中にある `settings.local.json` ファイルを開きます。覚えているかと思いますが、ここには `pre-tool use hooks` と `post-tool use hooks` のリストがあります。先ほどお話ししたように、特定のファイルの中身をClaudeに読ませないようにしたいので、`pre-tool use hook`（ツール実行前のフック）を作成します。)

> I already added in a little configuration section right here for us just to save us a little bit of typing. All we need to do is fill in the matcher and the command. First is the matcher. The matcher is going to be the tools that we want to watch for. In our case, as we discussed, we want to watch for calls to the `read` | `grep` tools.
(入力の手間を省くために、少し設定セクションを追加しておきました。やるべきことは、`matcher`（マッチャー）と `command`（コマンド）を埋めるだけです。まずはマッチャーです。マッチャーは監視対象となるツールを指定します。今回のケースでは、前に話した通り、`read` または `grep` ツールへの呼び出しを監視したいと考えています。)

> Next up, we need to provide a command to run whenever Claude attempts to call those two tools. We could put in here any command you want—it can be a CLI, a call to a shell script, absolutely anything.
(次に、Claudeがそれら2つのツールを呼び出そうとした時に実行されるコマンドを提供する必要があります。ここにはどんなコマンドでも記述できます。CLIコマンドでも、シェルスクリプトの呼び出しでも、本当に何でも構いません。)

> To follow the pattern that I've already established inside the rest of this file, I'm going to call a Node.js script that I've placed ahead of time inside the `hooks` directory of this project. Inside the `hooks` directory, I put together a `read_hook.js` file. This is the file that I want to run whenever Claude attempts to call one of those two tools.
(このファイル内の他の部分ですでに確立しているパターンに従って、このプロジェクトの `hooks` ディレクトリにあらかじめ用意しておいた Node.js スクリプトを呼び出すことにします。`hooks` ディレクトリの中に、`read_hook.js` というファイルを用意しました。これが、Claudeがあの2つのツールのいずれかを呼び出そうとした際に実行したいファイルです。)

> So to call that, I'm going to replace the `true` right here, which is just a placeholder for right now, with `node ./hooks/read_hook.js`. I'm then going to save this file, and that's all we have to do inside of here.
(そのファイルを呼び出すために、今のところプレースホルダーとして置いている `true` を `node ./hooks/read_hook.js` に置き換えます。そしてファイルを保存します。ここでの作業はこれだけです。)

> Next up, we need to actually implement the command that's going to run any time Claude tries to call the `read` or the `grep` tools. That's going to be the `read_hook.js` file. At the top of this file, I've got some code that's going to read from standard in and parse that data as JSON. So this `tool_args` object right here, that's going to be the big JSON object I showed you in this diagram back over here. It's going to have properties like `session_id`, the tool name, the tool input, and so on. All we really need to do is take a look at that file path right there and decide whether or not it is trying to read the `.env` file.
(次は、Claudeが `read` や `grep` ツールを使おうとした時に実行されるコマンド、つまり `read_hook.js` の中身を実際に実装する必要があります。このファイルの冒頭には、標準入力を読み取ってJSONデータとしてパースするコードが既に書いてあります。この `tool_args` オブジェクトは、以前図でお見せした大きなJSONオブジェクトになります。`session_id`、ツール名、ツール入力などのプロパティを持っています。私たちがやるべきことは、そこにあるファイルパスを確認して、「それが `.env` ファイルを読もうとしているかどうか」を判断することだけです。)

> If it is, then we want to make sure that we exit from our program or our command here with an exit code of 2. And hopefully also log some information out to Claude that says, sorry, but you can't read that file.
(もしそうであれば、終了コード `2` でプログラム（コマンド）を終了させる必要があります。同時に、Claudeに対して「ごめん、そのファイルは読めないよ」という情報をログ出力してあげるのが望ましいです。)

> So you'll notice that back over here, I've already got some code that's going to read that file path. You'll also notice that there's a fallback of looking at `toolInput.path` right here. I'll tell you why that's added in in just a moment.
(こちらに戻ると、ファイルパスを読み取るコードが既にあることに気づくでしょう。また、`toolInput.path` を見るようなフォールバック（予備の処理）があることにも気づくと思います。なぜこれが追加されているのかは後ほど説明します。)

> So now let's implement the TODO statement. We'll say if `readPath` includes `.env`. That means that Claude must be trying to read the `.md` file, and if that's the case, then I want to make sure that we block that operation and provide some logging feedback to Claude.
(では、TODOステートメントを実装しましょう。「もし `readPath` に `.env` が含まれていたら」と記述します。それはClaudeがそのファイルを読もうとしていることを意味するので、その場合は操作をブロックし、Claudeにログフィードバックを提供するようにします。)
※注: 原文で `.md` と言っていますが文脈的に `.env` の言い間違いと思われます。

> So I'm going to first add in a `console.error`, specifically a `console.error`, because we want to log to standard error. Remember, that's how we provide some feedback to Claude. And I'll say something like, "You cannot read the `.env` file." Then I'll do a `process.exit(2)`.
(まずは `console.error` を追加します。特に `console.error` を使う理由は、標準エラー出力にログを出したいからです。覚えていると思いますが、これがClaudeにフィードバックを伝える方法です。そして「`.env` ファイルは読めません」といったメッセージを出し、最後に `process.exit(2)` を実行します。)

> So now to test this out, I'm going to save the file and open up Claude Code. If you already have it open, make sure you restart Claude Code. You have to restart it to have any changes to your hooks take effect. I'm going to ask Claude to read the `CLAUDE.md` file, and it's probably going to attempt to, but as it attempts to read it, we're going to send back an error that says, "You cannot read the file."
(ではテストしてみましょう。ファイルを保存して Claude Code を開きます。もし既に開いている場合は、必ず再起動してください。フックの変更を反映させるには再起動が必要です。Claudeに `CLAUDE.md` ではなく（意図: .envだと思われる）ファイルを読むように頼んでみます。読もうとするでしょうが、「ファイルは読めません」というエラーが返されるはずです。)

> And Claude is hopefully going to realize that, sorry, you can't actually read this. As a matter of fact, it's even able to recognize that it was prevented by a read hook.
(そしてClaudeは「ごめん、実際には読めないんだ」と気づくはずです。実際、それが「read hookによって阻止された」ことさえ認識できます。)

> Now our hook should also be working on grep operations as well, so if I ask Claude to try the grep tool, this should also hopefully be forbidden as well. Let's see how it does, and yep, same thing—it is now forbidden.
(このフックは `grep` 操作でも機能するはずなので、Claudeにgrepツールを試すように頼んでみましょう。これも禁止されるはずです。どうなるか見てみると……うん、同じですね。禁止されました。)

> So that is a working hook that we have put together. Now this hook is not terribly useful, and I'm going to show you a much more useful hook in just a moment.
(ということで、機能するフックが出来上がりました。ただ、このフック自体はそこまで便利というわけではありません。次回の講義では、もっと役に立つフックをお見せします。)
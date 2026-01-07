# 07. The Claude Code SDK - Transcript

**1. SDKの紹介 (Introduction to the SDK)**
> As we were looking at the query review hook a moment ago, we got a brief look at the Claude Code SDK. The SDK allows you to use Claude Code programmatically. You can use the SDK via the CLI, TypeScript library, or Python library. This is the exact same Claude Code that you already use at the terminal. It has all the same tools and will use them to complete a given task. The SDK is most useful as part of a larger pipeline or tool, as we saw in that hook a moment ago. You can easily wire in Claude Code as part of a larger process to add intelligence to a given workflow.
>
> (先ほどクエリレビュー用のHookを見ていた時、Claude Code SDKについて少し触れました。SDKを使うと、Claude Codeをプログラム的に利用できます。CLI、TypeScriptライブラリ、またはPythonライブラリ経由で使用できます。これは、ターミナルで使っているのと全く同じClaude Codeです。同じツールをすべて持っており、与えられたタスクを完了するためにそれらを使用します。SDKは、先ほどのHookで見たように、より大きなパイプラインやツールの一部として使う時に最も有用です。より大きなプロセスの一部としてClaude Codeを簡単に組み込み、ワークフローにインテリジェンスを加えることができます。)

**2. TypeScript SDKのデモ準備 (Setting Up TypeScript SDK Demo)**
> Now, I'd like to give you a quick demonstration of the TypeScript SDK in particular by adding it into our existing project.
>
> (では、TypeScript SDKを既存のプロジェクトに追加する形で、簡単なデモンストレーションをお見せしたいと思います。)

> Back inside my editor, I'm going to find the `SDK.ts` file inside the root project directory. Inside of here, I put together just a little bit of code to get us started with the SDK. I'm going to update the prompt at the top and ask Claude to look for duplicate queries inside the `src/queries` directory.
>
> (エディタに戻り、ルートプロジェクトディレクトリ内にある `SDK.ts` ファイルを見つけます。ここには、SDKを始めるための少しのコードを用意しておきました。上部のプロンプトを更新して、`src/queries` ディレクトリ内の重複クエリを探すようにClaudeに依頼します。)

**3. SDKの実行 (Running the SDK)**
> Then I'm going to save this file and to run it, I'll open up my terminal and execute `npm run SDK`. Now, this is not a built-in command or anything like that, just so you know. Behind the scenes, it just executes this file as a normal TypeScript file. I just put together this little shortcut for us to make running a TypeScript file a little bit easier.
>
> (このファイルを保存し、実行するためにターミナルを開いて `npm run SDK` を実行します。これは組み込みコマンドではありません。裏側では、このファイルを通常のTypeScriptファイルとして実行しているだけです。TypeScriptファイルの実行を少し簡単にするために、このショートカットを用意しておいたのです。)

> When we run this, we'll see the raw conversation between our local copy of Claude Code and the Claude Language Model, message by message. Eventually, we'll get kicked back to the command line. The very last message printed out will contain the final response from Claude.
>
> (これを実行すると、ローカルのClaude CodeとClaude言語モデルの間の生の会話が、メッセージごとに表示されます。最終的にコマンドラインに戻ります。最後に出力されるメッセージに、Claudeからの最終的な回答が含まれます。)

**4. 権限に関する注意点 (Gotcha: Permissions)**
> Now, there is a little bit of a gotcha around the SDK, and that is that by default it only has read abilities. In other words, it can only read files, directories, do grep operations, and so on. It does not have the ability to write, edit, or create files. To give it write permissions, you can either manually add in write permissions to the query call right here, or alternatively, you can add in some permission settings to your settings file inside of your `.claude` directory.
>
> (SDKには少し注意点があります。デフォルトでは読み取り機能のみを持っているということです。つまり、ファイルの読み取り、ディレクトリの参照、grep操作などしかできません。ファイルの書き込み、編集、作成の能力は持っていません。書き込み権限を与えるには、ここでクエリ呼び出しに手動で書き込み権限を追加するか、または `.claude` ディレクトリ内の設定ファイルに権限設定を追加することもできます。)

**5. 編集権限の追加デモ (Demo: Adding Edit Permission)**
> Let me show you how we can allow the SDK to use the edit tool within this project. I'm going to find the prompt argument right here. Right after it, I'll add in options, put in an object, `allowTools`, that'll be an array, and I'll put in `edit`. I'm then going to update the prompt at the top, and I'll ask it to add a description to the `package.json` file. Now I'm going to save this and run `npm run SDK` once again. Once it is complete, I can open up the `package.json` file, and I will see that it did, in fact, add in a description. So now it definitely has the ability to edit files.
>
> (このプロジェクト内でSDKに編集ツールの使用を許可する方法をお見せしましょう。ここでprompt引数を見つけます。その直後に、optionsを追加し、オブジェクトを入れ、`allowTools` という配列を用意して、`edit` を入れます。次に上部のプロンプトを更新して、`package.json` ファイルに説明を追加するように依頼します。これを保存して、再度 `npm run SDK` を実行します。完了したら、`package.json` ファイルを開くと、実際に説明が追加されているのが分かります。これで確実にファイルを編集する能力を持っています。)

**6. まとめ (Conclusion)**
> As I mentioned earlier, the Claude Code SDK is most useful as part of other tools. I would encourage you to think of opportunities to use it in helper commands, scripts, or probably most notably, hooks inside of your own projects.
>
> (先ほど述べた通り、Claude Code SDKは他のツールの一部として最も有用です。ヘルパーコマンド、スクリプト、そしておそらく最も注目すべきは、自分のプロジェクト内でのHooksで使用する機会を考えてみることをお勧めします。)
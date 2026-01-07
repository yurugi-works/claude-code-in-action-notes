# Controlling Context - Transcript

**1. 基本的な制御と中断 (Basic Interrupting)**
> In this video, I'd like to show you a couple of different techniques for controlling and directing the flow of conversation. Here's a basic example right away. I'm going to ask Claude to write tests for some functions written into an authentication file. Claude quickly comes up with a plan for authoring several different tests. However, I know that testing this file is a little tough, and I'd like Claude to only test one thing at a time.
>
> To interrupt Claude, I can press escape. This will stop Claude in its tracks, allowing me to suggest a different path.
>
> (この動画では、会話の流れを制御し、方向付けするためのいくつかの異なるテクニックを紹介します。すぐに基本的な例を見てみましょう。私はClaudeに、認証ファイルに書かれたいくつかの関数のテストを書くように頼みます。Claudeはすぐに、いくつかの異なるテストを作成するための計画を立てます。しかし、私はこのファイルのテストが少し難しいことを知っており、Claudeには一度に1つのことだけをテストしてもらいたいと考えています。Claudeを中断するには、Escapeキーを押します。これでClaudeの動きが止まり、別の道筋を提案できるようになります。)

**2. 記憶の活用 (# for Memories)**
> Combining escape along with memories is a really powerful way to fix errors that Claude makes repeatedly. Here's an example. I'm going to ask Claude to write tests for the same file again. This time around, it will attempt to read a test configuration file that doesn't actually exist.
>
> Now, this is an error that I've seen Claude make before on this project. So to stop this mistake from being repeated, I'll very quickly hit escape. I'll then use the pound shortcut to add in a memory about the correct name of this test config file. And now I probably won't have to see this error again.
>
> (Escapeキーを「記憶（Memories）」と組み合わせるのは、Claudeが繰り返し犯す間違いを修正する非常に強力な方法です。例を見てみましょう。私はClaudeに同じファイルのテストを書くように再度頼みます。今回は、実際には存在しないテスト設定ファイルを読み込もうとします。さて、これは以前にもこのプロジェクトでClaudeが犯したのを見たことがあるエラーです。そこで、この間違いが繰り返されるのを防ぐために、私はすぐにEscapeを押します。そして、ポンド記号（#）のショートカットを使って、このテスト設定ファイルの正しい名前についての記憶を追加します。これで、おそらく二度とこのエラーを見ることはないでしょう。)

**3. 実践例: 不要なコンテキストの排除 (Practical Example)**
> Some of these conversation control shortcuts seem like they're just for convenience, but used correctly, they can really improve Claude's ability to work effectively and stay on task. So let me show you a more practical example. Inside the `auth.ts` file, there are four different functions, and I would like to get Claude to write tests for each of them one at a time. First, starting on a function called `createSession`. Claude will definitely attempt to write the tests, but as it is running them, it runs into an error and spends a little bit of time debugging it. It turns out there was a package that I forgot to install. Eventually, the tests are completed and working, and it's time to start working on the next set of tests.
>
> But here's the thing. In my conversation history, there is now a lot of back and forth around that broken package. Now this is a bunch of context that is not at all relevant to writing the next set of tests. Ideally, we would be able to jump back in time and go back to the previous message we sent and just update it to say, write tests for a Git session.
>
> Now the benefit here is that we maintain the context where Claude already took a look at the contents of the `auth.ts` file, and it already knows what we're talking about when we refer to Git session. And because we dumped all those extra messages that were just about debugging, we're not going to have as much distraction going on here. So again, Claude can really just stay focused and on task.
>
> (これらの会話制御ショートカットのいくつかは、単なる利便性のためのものに見えるかもしれませんが、正しく使えば、Claudeが効果的に働き、タスクに集中し続ける能力を本当に向上させることができます。そこで、より実践的な例をお見せしましょう。`auth.ts`ファイル内には4つの異なる関数があり、私はClaudeにそれらのテストを1つずつ書いてもらいたいと考えています。まず、`createSession`という関数から始めます。Claudeは間違いなくテストを書こうとしますが、実行中にエラーに遭遇し、デバッグに少し時間を費やします。私がインストールし忘れていたパッケージがあったことが判明します。最終的にテストは完了して動作し、次のテストの作成に取り掛かる時間になります。しかし、ここで問題があります。私の会話履歴には、その壊れたパッケージに関するやり取りがたくさん残っています。これは、次のテストセットを書くのには全く関係のない大量のコンテキストです。理想的には、時間をさかのぼって、以前送信したメッセージに戻り、「Gitセッションのテストを書いて」と言うように更新できればいいのですが。ここでのメリットは、Claudeがすでに`auth.ts`ファイルの内容を確認しており、私たちがGitセッションについて言及したときに何を話しているのかをすでに知っているというコンテキストを維持できることです。そして、デバッグに関する余分なメッセージをすべて捨てたので、ここではそれほど気が散ることがありません。繰り返しになりますが、Claudeは本当に集中してタスクに取り組むことができます。)

**4. 会話の巻き戻し (Rewinding with Double Escape)**
> To go back in the conversation history, hit escape twice. This will show you all the different messages that you have sent, so you can rewind back to a previous point in time and skip over some intermediate conversation.
>
> (会話履歴をさかのぼるには、Escapeを2回押します。これにより、送信したすべてのメッセージが表示されるため、過去の時点まで巻き戻して、途中の一部の会話をスキップすることができます。)

**5. コンテキストの圧縮 (/compact)**
> Claude is now going to start working on the next set of tests. This time around, Claude stays super focused, but unfortunately, it runs into a number of issues. It eventually resolves them and gets the test to pass. Now at this point, Claude has been working by itself for several minutes and has a really good idea of how to write tests for this file. At the same time, once again, we have a bunch of context in this conversation history. When it is time to write tests for the next function, I'm going to use a command called `compact`. The `compact` command will take all the messages in the current conversation and summarize them.
>
> Compact is really useful when Claude has learned a lot about the current task and you want to maintain that knowledge as it goes into the next task.
>
> (Claudeはこれで次のテストセットの作業を開始します。今回はClaudeは非常に集中していますが、残念ながらいくつかの問題に遭遇します。最終的にそれらを解決し、テストをパスさせます。この時点で、Claudeは数分間自律的に作業しており、このファイルのテストを書く方法について本当によく理解しています。同時に、再び会話履歴には大量のコンテキストがあります。次の関数のテストを書く時間になったら、`compact`というコマンドを使用します。`compact`コマンドは、現在の会話のすべてのメッセージを取得し、それらを要約します。Compactは、Claudeが現在のタスクについて多くを学んでおり、次のタスクに進む際にもその知識を維持したい場合に本当に役立ちます。)

**6. コンテキストの消去 (/clear)**
> The last context-related command to be aware of is the `clear` command. `Clear` will dump the entire conversation history, allowing you to start off from scratch. Clear is most useful anytime you are about to start on a completely different task unrelated to the current one. I recommend using these shortcuts quite a bit, particularly when you are changing between tasks or anytime you are having a long-running conversation with Claude. In the remainder of this course, we'll use them several times to make sure that Claude stays on task and focused.
>
> (最後に知っておくべきコンテキスト関連コマンドは、`clear`コマンドです。`Clear`は会話履歴全体を破棄し、最初からやり直すことを可能にします。Clearは、現在のタスクとは無関係な全く別のタスクを開始しようとしているときに最も役立ちます。特にタスクを切り替えるときや、Claudeと長く会話をしているときは、これらのショートカットを頻繁に使うことをお勧めします。このコースの残りの部分では、Claudeがタスクに集中し続けるようにするために、これらを何度か使用します。)
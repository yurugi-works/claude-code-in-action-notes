# MCP Servers with Claude Code - Transcript

**1. MCPサーバーの導入 (Introduction to MCP Servers)**
> You can add new tools and capabilities to Claude Code through the use of MCP servers. These MCP servers either run remotely or locally on your machine. A very popular MCP server named Playwright gives Claude Code the ability to control a browser. Let me show you how to add it to Claude Code.
>
> And then we'll use it to develop our app a little bit more. To install this server at your terminal, not inside of Claude Code, we'll execute `Claude MCP add`, and then a name for this MCP server. I'm going to name it Playwright. After the name, we'll add in a command that will start up the server locally on your machine.
>
> (MCPサーバーを使用することで、Claude Codeに新しいツールや機能を追加できます。これらのMCPサーバーは、リモートまたはローカルのマシン上で動作します。非常に人気のある「Playwright」というMCPサーバーは、Claude Codeにブラウザを制御する能力を与えます。Claude Codeへの追加方法をお見せしましょう。そして、それを使ってアプリをもう少し開発してみます。このサーバーをインストールするには、Claude Code内ではなくターミナルで、`Claude MCP add` を実行し、そのMCPサーバーの名前を指定します。私は「Playwright」と名付けます。名前の後に、ローカルマシン上でサーバーを起動するためのコマンドを追加します。)

**2. 権限の設定 (Managing Permissions)**
> We can then start Claude Code and ask it to open a browser and navigate to our application at `localhost:3000`. Before the browser opens, you might notice that you are required to give permission for that tool to run. If you get tired of all those permission pop-ups, you can open up the Claude directory and modify the `settings.local.json` file.
>
> And then, inside the `allow` array, you can add in a string of `MCP__`. Notice there are two underscores there, `Playwright`. This allows Claude Code to make use of this MCP server and the tools inside of it in any way it wants without requiring you to provide permission every time.
>
> If you restart Claude Code and then ask it to open a browser again, it will do so without requiring you to give permission.
>
> (その後、Claude Codeを起動し、ブラウザを開いて `localhost:3000` のアプリケーションに移動するように依頼できます。ブラウザが開く前に、ツールの実行許可を求められることに気づくかもしれません。毎回許可ポップアップが出るのにうんざりした場合は、Claudeディレクトリを開き、`settings.local.json` ファイルを修正できます。そして、`allow` 配列の中に、文字列 `MCP__` を追加できます。`Playwright` の前にアンダースコアが2つあることに注意してください。これにより、Claude CodeはこのMCPサーバーとその中のツールを、毎回許可を求めることなく自由に使えるようになります。Claude Codeを再起動してから再度ブラウザを開くように頼むと、許可を求められることなく実行されます。)

**3. 実践例: コンポーネント生成の改善 (Improving Component Generation)**
> There are an incredible number of ways that you can use the Playwright MCP server. Let me show you one that would be really applicable to the project we are working on right now.
>
> Back inside my editor, I'm going to find the `src/lib/prompts/generation.tsx` file. This is the prompt that is used to actually generate the components that you ask for inside of our app. So I want to allow Claude Code to make use of the browser, generate a component on its own, and then tweak this prompt on its own based upon the generated component.
>
> (Playwright MCPサーバーの使い方は驚くほどたくさんあります。現在取り組んでいるプロジェクトに本当に応用できそうな例を一つお見せしましょう。エディタに戻り、`src/lib/prompts/generation.tsx` ファイルを探します。これは、アプリ内で要求したコンポーネントを実際に生成するために使用されるプロンプトです。そこで私は、Claude Codeがブラウザを使用し、独自にコンポーネントを生成し、生成されたコンポーネントに基づいてこのプロンプトを独自に微調整できるようにしたいと考えています。)

**4. 改善プロセス (Improvement Process)**
> And hopefully, we'll end up with some better-looking components being generated out of our app. So let me show you how we would do that. Back inside of Claude Code, I'm going to ask it to navigate to `localhost:3000`, attempt to generate a component, take a look at the generated source code, evaluate the styling, and then update our prompt inside that generation file.
>
> We'll end up with, at the end of the day, better styling on our generated components. So let's see how it does. Claude is going to first open up the browser and attempt to generate a component. And looking at some of the commentary from Claude here, it looks like it's not quite so happy.
>
> Actually, notice that it complains about a very common style that's used in applications like this, a purple-to-blue kind of gradient. Claude is then going to update our prompt and try to generate a new component.
>
> (うまくいけば、アプリから生成されるコンポーネントの見た目が良くなるでしょう。その方法をお見せします。Claude Codeに戻り、`localhost:3000` に移動し、コンポーネントの生成を試み、生成されたソースコードを見て、スタイリングを評価し、その生成ファイル内のプロンプトを更新するように依頼します。最終的には、生成されるコンポーネントのスタイリングが改善されるはずです。どうなるか見てみましょう。Claudeはまずブラウザを開き、コンポーネントの生成を試みます。ここでのClaudeのコメントを見ると、あまり満足していないようです。実際、このようなアプリケーションでよく使われる、紫から青へのグラデーションのようなありふれたスタイルについて不満を述べていることに注目してください。Claudeはその後、プロンプトを更新し、新しいコンポーネントの生成を試みます。)

**5. 結果と考察 (Results and Conclusion)**
> I'll be honest with you, this actually gave a much better result than I ever expected. This testimonial card actually looks really, really great. On these results alone you can immediately get a sense that MCP servers really open the door to a lot of interesting use cases, and I highly recommend you look into some MCP servers that might aid Claude in developing in a project you personally are working on.
>
> (正直に言うと、これは予想していたよりもはるかに良い結果をもたらしました。この証言カード（Testimonial Card）は本当に素晴らしく見えます。これらの結果を見るだけでも、MCPサーバーが多くの興味深いユースケースへの扉を開くことをすぐに感じ取れるでしょう。あなたが個人的に取り組んでいるプロジェクトの開発を支援するかもしれないMCPサーバーを調べてみることを強くお勧めします。)
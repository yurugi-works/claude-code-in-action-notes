# Custom Commands - Transcript

**1. 組み込みコマンドとカスタムコマンド (Built-in and Custom Commands)**
> When you run `Cloud Code`, you can enter a forward slash and see a bunch of commands that are built into `Cloud Code` by default.
>
> In addition to these default commands, you can easily add your own custom commands as well. Custom commands are useful for automating repetitive tasks that you find yourself running frequently.
>
> (Cloud Codeを実行すると、スラッシュを入力して、Cloud Codeにデフォルトで組み込まれている多数のコマンドを確認できます。これらのデフォルトコマンドに加えて、独自のカスタムコマンドも簡単に追加できます。カスタムコマンドは、頻繁に実行する繰り返しタスクを自動化するのに役立ちます。)

**2. カスタムコマンドの作成手順 (How to Create a Command)**
> Let me show you an example of how to make one. Inside my project directory, I'll find the `.cloud` folder. Inside there, I'll make a new directory called `commands`. Then, inside that, I'll make a new file called `audit.md`. The name of the file we create—in this case, `audit`—is going to be the name of the command we eventually run.
>
> (作成例をお見せしましょう。プロジェクトディレクトリ内に `.cloud` フォルダ（※注: 正しくは `.claude`）があります。その中に `commands` という新しいディレクトリを作成します。そしてその中に `audit.md` という新しいファイルを作成します。作成するファイル名（この場合は `audit`）が、最終的に実行するコマンド名になります。)

**3. 実践例: 依存関係の監査 (Audit Command Example)**
> The goal of this command is going to be to audit all the different dependencies that have been installed into this project, update them if there are any vulnerabilities, and then run tests to make sure that nothing actually broke. Once you have created the command file, you'll then restart Cloud Code. Don't forget to restart it. When you reopen Cloud Code, put in `/audit`.
>
> This will then display the command that you just created. You can then run this, and in this case, it will do exactly what we asked Cloud Code to do. It'll run a command, see if there are any vulnerable packages, fix them if necessary, and then run tests.
>
> (このコマンドの目的は、このプロジェクトにインストールされているすべての依存関係を監査し、脆弱性がある場合は更新し、その後テストを実行して何も壊れていないことを確認することです。コマンドファイルを作成したら、Cloud Codeを再起動します。再起動を忘れないでください。Cloud Codeを再度開いたら、`/audit` と入力します。すると、作成したばかりのコマンドが表示されます。これを実行すると、Cloud Codeに依頼した通りのことを実行します。コマンドを実行し、脆弱なパッケージがあるか確認し、必要なら修正し、その後テストを実行します。)

**4. 引数の利用 (Command Arguments)**
> Commands can also receive arguments. Let me show you an example. I'm going to make another command called `WriteTests`.
>
> Whenever I run this command, I want to have some tests created for a very particular file inside my project. Inside the command text, I'm going to put in a placeholder of `$ARGUMENTS`. Whenever I run the command, if I pass in a path to a file, that path will be inserted at `$ARGUMENTS`.
>
> (コマンドは引数を受け取ることもできます。例をお見せしましょう。`WriteTests` という別のコマンドを作ります。このコマンドを実行するときはいつでも、プロジェクト内の特定のファイルに対してテストを作成させたいとします。コマンドテキストの中に、`$ARGUMENTS` というプレースホルダーを入れます。コマンドを実行するときに、ファイルへのパスを渡すと、そのパスが `$ARGUMENTS` の場所に挿入されます。)

**5. 引数の柔軟性 (Flexibility of Arguments)**
> So now I can restart Claude Code again, and then execute the `WriteTests` command. To be clear, the arguments we pass in don't have to be a file path; it can be any string we want to pass in. So I might casually ask for tests for a file in some particular folder, giving Claude just a little bit of direction on where to look.
>
> (これで再びClaude Codeを再起動し、`WriteTests` コマンドを実行できます。はっきりさせておきますが、渡す引数はファイルパスである必要はありません。渡したい任意の文字列で構いません。ですので、特定のフォルダにあるファイルのテストを軽く依頼して、Claudeに探す場所のヒントを与えるだけ、という使い方もできます。)
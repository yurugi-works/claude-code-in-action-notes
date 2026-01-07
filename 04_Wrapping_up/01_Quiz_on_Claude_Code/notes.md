# 01. Quiz on Claude Code

## 概要
このセクションはClaude Codeに関する理解度確認テスト（クイズ）でした。

## 内容
*   講義動画やハンズオンで学んだ内容を確認するための選択式テスト

## 結果
*   **8問中6問正解 (75%)**
*   所要時間: 2分
*   間違った問題: Question 1, Question 5

---

## 間違った問題の解説

### Question 1: 言語モデルの根本的な制限について

**問題:**
> What is the fundamental limitation of language models that necessitates the use of a tool system in coding assistants?
> (コーディングアシスタントでツールシステムの使用を必要とする、言語モデルの根本的な制限とは？)

**正解:**
> They can only process text input/output and cannot directly interact with external systems
> (テキストの入出力しか処理できず、外部システムと直接やり取りできない)

**解説:**
Claudeなどの言語モデルは、本質的には **「テキストを受け取り、テキストを返す」** ことしかできません。
*   ファイルを読むこと、ファイルを書くこと、ターミナルでコマンドを実行すること...これらは全て「外部システムとのやり取り」です。
*   言語モデル単体ではこれができないため、**ツールシステム** が必要になります。
*   Claude Codeは、この制限を乗り越えるために `Read`, `Write`, `Bash` などのツールを通じて外部とやり取りしています。

---

### Question 5: カスタムコマンドでパラメータを受け取る方法

**問題:**
> How do you create a custom command in Claude Code that accepts runtime parameters?
> (Claude Codeで実行時パラメータを受け取るカスタムコマンドを作成する方法は？)

**正解:**
> Include $ARGUMENTS placeholder in the markdown command file
> (マークダウンコマンドファイルに `$ARGUMENTS` プレースホルダーを含める)

**解説:**
Claude Codeのカスタムコマンドは `.claude/commands/` ディレクトリに `.md` ファイルとして作成します。
*   実行時にパラメータを渡したい場合、ファイル内に `$ARGUMENTS` と書いておくと、実行時に指定した値に置換されます。
*   例:
    ```markdown
    # my-command.md
    以下のファイルをレビューしてください: $ARGUMENTS
    ```
*   実行: `/my-command src/main.ts`
*   結果: `$ARGUMENTS` が `src/main.ts` に置換される

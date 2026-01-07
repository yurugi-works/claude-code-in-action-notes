# 02. Defining hooks

## 概要
Hooksを使用することで、ツール実行の前後に割り込み処理を行い、Claudeの行動を細かく制御できます。ここではHookの作成手順、データ構造、制御フローについて学びます。

## 学習メモ

### 1. Hookの作成手順 (Building a Hook)
Hookを作成するには4つのステップがあります。
1.  **タイプの決定:** PreToolUse（実行阻止可能）か PostToolUse（事後処理）か決める。
2.  **監視対象の決定:** どのツール（Read, Writeなど）をトリガーにするか指定する。
3.  **コマンドの作成:** 標準入力(stdin)からJSONデータを受け取るコマンドを書く。
4.  **フィードバック:** 必要に応じて終了コードで許可/ブロックを伝え、メッセージを返す。

### 2. 利用可能なツール (Available Tools)
*   現在利用可能なツールを知るには、Claudeに直接「ツールリストを教えて」と聞くのが早いです。
*   MCPサーバーを追加するとツールが増えるため、この方法は特に有効です。

### 3. データ構造 (Tool Call Data Structure)
Hookコマンド実行時、標準入力(stdin)に以下のようなJSONが送られてきます。

```json
{
  "session_id": "2d6a1e4d-6...",
  "transcript_path": "/Users/sg/...",
  "hook_event_name": "PreToolUse",
  "tool_name": "Read",
  "tool_input": {
    "file_path": "/code/queries/.env"
  }
}
```
この `tool_name` や `tool_input` (file_pathなど) を解析して、許可するかどうかを判断します。

### 4. 終了コードと制御フロー (Exit Codes)
Hookコマンドの終了コード(Exit Code)でClaudeに意思を伝えます。

*   **Exit Code 0:** **許可 (Allow)**。通常通りツールを実行させる。
*   **Exit Code 2:** **ブロック (Block)**。ツール実行を阻止する（※PreToolUseのみ）。
    *   この時、**標準エラー出力 (stderr)** に書き込んだメッセージが、Claudeへのフィードバック（ブロック理由）として送信されます。

### 5. 実践例 (Example Use Case)
**「.env ファイルへのアクセス禁止」**
*   機密情報が含まれる `.env` を読ませたくない場合。
*   `Read` ツールだけでなく、`Grep` ツールもファイル内容を読み取れるため、両方を監視対象(Matcher)にする必要があります。
*   ファイルパスをチェックし、禁止ファイルであれば Exit Code 2 で終了し、警告メッセージを送ります。

# 03. Implementing a hook

## 概要
前の講義で定義したHookを実際に実装し、`.env` ファイルへのアクセスをブロックするセキュリティフックを構築します。
実際にハンズオンで行った内容の理論的な裏付けとなります。

## 学習メモ

### 1. 設定ファイルの構成 (The Configuration)
`.claude/settings.local.json` に以下を設定します。
*   **Matcher**: `Read|Grep`
    *   `|` (パイプ) はOR条件。`Read` ツールまたは `Grep` ツールが呼ばれた時に反応します。
*   **Command**: `node ./hooks/read_hook.js`
    *   実行するスクリプトを指定します。

### 2. ツール呼び出しデータ (Tool Call Data)
Hookスクリプトは、標準入力 (stdin) から以下の情報をJSON形式で受け取ります。
*   Session ID (セッションID)
*   Tool Name (ツール名: Read, Grepなど)
*   **Tool Input Parameters** (入力パラメータ: ファイルパスなど)

### 3. スクリプトの実装ロジック
Node.jsスクリプト (`read_hook.js`) の基本構造：
1.  **標準入力の読み込み**: `stdin` からデータを全て受け取る。
2.  **JSONパース**: 文字列をオブジェクトに変換。
3.  **パスの抽出**: `tool_input.file_path` などから対象ファイルパスを取得。
4.  **判定とブロック**:
    *   `.env` がパスに含まれていればブロックする。
    *   **重要**: `process.exit(2)` で終了すると、Claudeに対して「ユーザー（フック）によって拒否された」というエラーとして伝わる。

### 4. メリット
*   **Proactive protection (予防的保護)**: 読み込まれてから消すのではなく、読み込む「前」に止める（Pre-tool hookならでは）。
*   **Transparent operation (透明性)**: エラーメッセージ (`console.error`) がClaudeに伝わるため、Claude自身も「あ、これは許可されていないんだな」と理解できる。

## 実践
ハンズオンにて、実際に `hooks/read_hook.js` を作成し、`npm run claude` で動作確認済み。
`.env` の読み取りが阻止されることを確認しました。

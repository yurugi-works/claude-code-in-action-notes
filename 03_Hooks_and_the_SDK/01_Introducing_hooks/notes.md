# 10. Introducing hooks

## 概要
Hooks（フック）は、Claudeがツールを実行しようとする「直前」または「直後」に、独自のコマンドを割り込ませる機能です。これにより、自動フォーマットやテスト実行、セキュリティ制御などのワークフローを構築できます。

## 学習メモ

### 1. Hooksの仕組み (How Hooks Work)
通常、Claudeは「思考 → ツール実行 → 結果受け取り」というサイクルで動きます。Hookはこの「ツール実行」の前後に介入します。

*   **PreToolUse hooks (実行前フック):**
    *   ツールが呼ばれる **前** に実行される。
    *   実行内容を検索し、**許可(Allow)** したり、**ブロック(Block)** してエラーを返したりできる。
    *   用途: 特定ファイルのアクセス禁止、危険なコマンドのブロックなど。

*   **PostToolUse hooks (実行後フック):**
    *   ツールが呼ばれた **後** に実行される。
    *   実行は止められないが、追加処理やフィードバックを行える。
    *   用途: ファイル保存後の自動フォーマット、テスト実行、Lintチェックなど。

### 2. 設定ファイルの場所 (Configuration)
HooksはClaudeの設定ファイル (`settings.json`) に記述します。
*   **Global:** `~/.claude/settings.json` (全プロジェクト共通)
*   **Project:** `.claude/settings.json` (チーム共有用)
*   **Personal:** `.claude/settings.local.json` (個人用・コミットしない)
※ `/hooks` コマンドを使っても管理できます。

### 3. 具体的な用途 (Practical Applications)
| 用途 | 説明 |
| :--- | :--- |
| **Code formatting** | Claudeが編集した後、自動でPrettierなどを走らせる。 |
| **Testing** | ファイル変更後にテストを実行し、失敗したらClaudeに直させる。 |
| **Access control** | `.env` などの機密ファイルをClaudeに読ませないようにする。 |
| **Code quality** | 型チェックやLintを実行して、品質を担保する。 |
| **Logging** | Claudeがどのファイルを操作したかログに残す。 |

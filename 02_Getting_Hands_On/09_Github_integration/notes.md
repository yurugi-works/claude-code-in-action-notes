# 09. Github integration

Claude CodeをGitHub Actions内で動かし、自動化されたチームメンバーのように振る舞わせる公式連携機能について学びます。

## 1. 2つの主な機能 (Workflows)
*   **Mention Action (`@claude`):** 
    *   IssueやPull Request内で `@claude` とメンションすると起動。
    *   リクエストを分析し、コードベースにアクセスしてタスクを実行し、結果を返信してくれる。
*   **Pull Request Action:** 
    *   PRが作成されると自動的に起動。
    *   変更内容をレビューし、影響を分析してレポートを投稿してくれる。

## 2. セットアップ手順
Claude Codeのプロンプトで以下を実行します。
```bash
/install-github-app
```
これだけで、GitHub Appのインストール、APIキー設定、ワークフローファイル(`.github/workflows`)の生成までナビゲートしてくれます。

## 3. カスタマイズ (Customizing Workflows)
生成されたワークフローファイルは、プロジェクトに合わせて調整可能です。

*   **環境セットアップ (Project Setup):**
    *   Claudeが動く前に `npm run setup` や `npm run dev:daemon` などを実行させられる。
*   **カスタム指示 (Custom Instructions):**
    *   「依存関係はインストール済み」「サーバーはlocalhost:3000で稼働中」といったコンテキストを与える。
*   **MCPサーバー設定 (mcp_config):**
    *   GitHub Actions上でもPlaywrightなどのMCPツールを使えるようにJSONで構成できる。
*   **ツール権限 (Tool Permissions):**
    *   **【重要】** GitHub Actionsでは対話的な承認ができないため、`allowed_tools` に使用する全てのツール（`Bash(npm:*)`, `mcp__playwright__...` 等）を**個別に明記**する必要がある。
*   **注意点 (Cost):**
    *   この機能を利用するには、Claude APIの**有料APIキー**（クレジットカード登録）が必要です。Web版の無料枠とは別物なので注意が必要です。

## 4. ベストプラクティス
*   まずはデフォルトのワークフローから始める。
*   `custom_instructions` でプロジェクト固有の文脈をしっかり伝える。
*   MCPを使う場合は、ツール権限を明示的にリストアップする。

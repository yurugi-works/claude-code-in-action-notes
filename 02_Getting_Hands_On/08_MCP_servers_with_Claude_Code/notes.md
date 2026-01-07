# 08. MCP Servers with Claude Code (MCPサーバー)

MCP (Model Context Protocol) サーバーを追加することで、Claude Codeの機能を拡張できます。

## 1. MCPとは？
*   リモートまたはローカルで動作するサーバー。
*   Claudeに、通常は持っていない新しいツールや能力を提供する。
*   **代表例:** `Playwright` (Webブラウザ操作を可能にする)

## 2. Playwright MCP Server の導入
Web開発ワークフローを強力にします。

### インストールコマンド (ターミナルで実行)
```bash
claude mcp add playwright npx @playwright/mcp@latest
```
*   これにより、"playwright" という名前でサーバーが追加され、ローカルで起動するコマンドが設定されます。

### 権限管理 (Permissions)
毎回許可を求められるのが面倒な場合、設定ファイルで事前承認できます。

*   **ファイル:** `.claude/settings.local.json`
*   **設定内容:**
    ```json
    {
      "permissions": {
        "allow": ["mcp__playwright"],
        "deny": []
      }
    }
    ```
    (注意: アンダースコアは2つ `__` です)

## 3. 実践例: 視覚的な確認によるコンポーネント改善
コードだけでなく、ブラウザ上の見た目（ビジュアル）をClaudeに見せることで、デザインの質を向上させます。

*   **ワークフロー例:**
    1.  Claudeがブラウザを開き、アプリ(`localhost:3000`)にアクセス。
    2.  生成されたコンポーネントの見た目やコード品質を分析。
    3.  その結果に基づいて、生成プロンプト自体を改善。
    4.  改善されたプロンプトで再生成。
*   **具体的な指示例 (日本語版):**
    > 「localhost:3000 にアクセスして、基本的なコンポーネントを生成してみて。その見た目（スタイリング）を確認した後、今後より高品質なコンポーネントが生成されるように @src/lib/prompts/generation.tsx の生成プロンプトを更新してください。」
*   **具体的な指示例 (英語版):**
    > "Navigate to localhost:3000, generate a basic component, review the styling, and update the generation prompt at @src/lib/prompts/generation.tsx to produce better components going forward."
*   **メリット:**
    *   一般的なデザイン（よくある紫～青のグラデーションなど）から、より独創的で創造的なデザイン（暖色の夕日グラデーション、非対称レイアウトなど）へと進化させられる。
    *   「実際の見た目」に基づいて判断できるのが最大の強み。

## 4. その他のMCPサーバー
*   データベース操作
*   APIテスト / モニタリング
*   ファイルシステム操作
*   クラウドサービス連携
*   開発ツールの自動化

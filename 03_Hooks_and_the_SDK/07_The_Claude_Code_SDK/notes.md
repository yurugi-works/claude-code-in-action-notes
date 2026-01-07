# 07. The Claude Code SDK

## 概要
Claude Code SDKを使うと、アプリケーションやスクリプトから **プログラム的に** Claude Codeを実行できます。
TypeScript、Python、CLIで利用可能で、ターミナルで使っているのと同じClaude Codeの機能を、より大きなワークフローに統合できます。

## 学習メモ

### 1. SDKの主な特徴
| 特徴 | 説明 |
|------|------|
| **プログラム実行** | コードからClaude Codeを呼び出せる |
| **同じClaude Code** | ターミナル版と全く同じ機能・ツールにアクセス可能 |
| **設定の継承** | 同じディレクトリのClaude Codeインスタンスから設定を継承 |
| **読み取り専用がデフォルト** | 安全のため、書き込み権限はオプトイン |
| **パイプライン向き** | より大きなツールやパイプラインの一部として最も有用 |

### 2. 使用例（3つの方法）
#### CLI
```bash
claude -p "Look for duplicate queries"
```

#### TypeScript
```typescript
import { query, SDKMessage } from "@anthropic-ai/claude-code";

const prompt = "Look for duplicate queries";

for await (const message of query({ prompt })) {
  console.log(message);
}
```

#### Python
```python
import anyio
from claude_code_sdk import query

async def main():
    prompt = "Look for duplicate queries"
    async for message in query(prompt=prompt):
        print(message)

anyio.run(main)
```

### 3. 権限とツール
*   **デフォルト**: 読み取り専用（ファイル読み込み、ディレクトリ検索、grep操作のみ）
*   **書き込み許可**: `allowedTools` オプションで明示的に指定する必要がある

```typescript
for await (const message of query({
  prompt,
  options: {
    allowedTools: ["Edit"]  // 編集ツールを許可
  }
})) {
  console.log(JSON.stringify(message, null, 2));
}
```

*   `.claude` ディレクトリ内の設定ファイルで、プロジェクト全体の権限を設定することも可能

### 4. 実践的な活用例
SDKは、開発ワークフローへの統合で真価を発揮します：

*   **Gitフック**: コード変更の自動レビュー
*   **ビルドスクリプト**: コードの分析・最適化
*   **ヘルパーコマンド**: コードメンテナンスタスク
*   **ドキュメント自動生成**: コードからドキュメントを生成
*   **CI/CDパイプライン**: コード品質チェック

### 5. 前回の講義との関連
前回（05. Useful hooks!）で学んだ「Query Duplication Prevention Hook」では、Hook内から **SDKを使って別のClaudeインスタンスを起動** していました。
これがまさにSDKの実践的な使用例です。

# Claude Code 初心者ガイド 🚀

このガイドは、Claude Code を初めて使う方に向けて、基本から実践まで丁寧に解説したドキュメントです。

---

## 📚 目次

1. [Claude Code とは](#1-claude-code-とは)
2. [インストールと初期設定](#2-インストールと初期設定)
3. [基本的な使い方](#3-基本的な使い方)
4. [主要な機能](#4-主要な機能)
5. [スラッシュコマンド](#5-スラッシュコマンド)
6. [Hooks（フック）の基本](#6-hooksフックの基本)
7. [便利な機能と Tips](#7-便利な機能と-tips)
8. [トラブルシューティング](#8-トラブルシューティング)
9. [まとめと次のステップ](#9-まとめと次のステップ)

---

## 1. Claude Code とは

### 1.1 概要

**Claude Code** は、Anthropic が開発した AI コーディングアシスタントです。単なるコード補完ツールではなく、**自分で判断して実行できる AI エージェント**として機能します。

### 1.2 主要な特徴

| 特徴 | 説明 |
|------|------|
| **ターミナルベース** | コマンドライン（CLI）から動作するインタラクティブなツール |
| **コードベース理解** | プロジェクト全体を理解し、文脈に基づいた支援を提供 |
| **自然言語対話** | 日本語を含む自然言語で指示が可能 |
| **実際の操作を実行** | ファイル編集、Git 操作、テスト実行などを自動で実行 |
| **IDE 統合** | VS Code や JetBrains IDE との連携が可能 |

### 1.3 Claude Code ができること

✅ **ルーチンタスクの自動実行**
- ファイルの作成・編集・削除
- テストの実行と結果分析
- ビルドプロセスの実行

✅ **Git ワークフローの管理**
- ブランチの作成・切り替え
- コミットメッセージの作成とコミット
- プルリクエストの作成

✅ **コードの理解と分析**
- 複雑なコードの説明
- バグの原因特定と修正
- リファクタリングの提案

✅ **カスタマイズと拡張**
- カスタムコマンドの作成
- Hooks による自動化
- MCP サーバーとの連携

---

## 2. インストールと初期設定

### 2.1 システム要件

**対応 OS:**
- macOS 10.15 以上
- Ubuntu 20.04 以上 / Debian 10 以上
- Windows 10 以上（WSL 1/2 または Git Bash）

**認証要件:**
- Claude Pro または Max のサブスクリプション
- または Anthropic Console での有料 API 利用

### 2.2 インストール方法

#### macOS / Linux / WSL の場合

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

#### Windows PowerShell の場合

```powershell
irm https://claude.ai/install.ps1 | iex
```

#### Homebrew を使用する場合（macOS）

```bash
brew install --cask claude-code
```

#### WinGet を使用する場合（Windows）

```powershell
winget install Anthropic.ClaudeCode
```

### 2.3 初期設定

**1. 初回起動**

```bash
claude
```

**2. 認証手続き**

- ブラウザが自動的に開きます
- Anthropic アカウントで OAuth 認証を完了
- ターミナルに戻ると使用可能になります

**3. 設定ファイルの場所**

- **ユーザー全体の設定**: `~/.claude/settings.json`
- **プロジェクト固有の設定**: `.claude/settings.json`（プロジェクトルート）

**4. インストールの確認**

```bash
# インストール診断を実行
claude /doctor

# バージョン確認
claude --version
```

---

## 3. 基本的な使い方

### 3.1 起動方法

#### インタラクティブモード（対話形式）

```bash
claude
```

これで Claude Code とチャット形式で対話できます。

#### 初期プロンプト付きで起動

```bash
claude "README.md の内容を説明してください"
```

#### 前のセッションを継続

```bash
claude -c
# または
claude --continue
```

#### プリントモード（コマンド実行して終了）

```bash
claude -p "テストを実行して結果を教えてください"
```

### 3.2 対話の基本

```
user> package.json を確認してください
Claude Code> （ファイルを読み込んで内容を分析）

user> npm のスクリプトに "lint" を追加してください
Claude Code> （package.json を編集）

user> その変更をコミットしてください
Claude Code> （git add と git commit を実行）
```

### 3.3 キーボードショートカット

| キー | 機能 |
|------|------|
| **Ctrl + C** | 現在の操作をキャンセル |
| **Ctrl + D** | セッション終了 |
| **Ctrl + L** | 画面クリア |
| **Esc** | Claude の現在の操作を停止 |
| **Esc Esc** | 過去のメッセージメニューを開く |
| **Shift + Enter** | 改行（メッセージを送信しない） |
| **Ctrl + A / Ctrl + E** | 行の開始 / 終了へ移動 |
| **Up / Down 矢印** | コマンド履歴を遡る / 進む |

---

## 4. 主要な機能

### 4.1 ファイル操作

Claude Code はファイルの読み書きを自動的に行います。

#### ファイルの読み込み

```
"package.json を見てください"
"src/index.ts の内容を確認してください"
```

#### ファイルの編集

```
"この関数に型定義を追加してください"
"コメントを日本語に翻訳してください"
"console.log を削除してください"
```

#### ファイルの作成

```
"tsconfig.json を作成してください"
"src/utils/logger.ts にロガーユーティリティを作成してください"
```

#### ファイルの削除

```
"不要になった古いマイグレーションファイルを削除してください"
```

### 4.2 コード編集

#### リファクタリング

```
"この関数を async/await に書き換えてください"
"重複しているコードを共通関数として抽出してください"
```

#### バグ修正

```
"TypeError が発生しています。以下がエラーメッセージです：
 [エラーメッセージを貼り付け]
 原因を特定して修正してください"
```

#### 型の追加

```
"JavaScript ファイルに TypeScript 型を追加してください"
"API レスポンスの型定義を作成してください"
```

### 4.3 検索・分析

#### コード検索

```
"このプロジェクト内で使われている環境変数を全て見つけてください"
"TODO コメントがあるファイルをリストアップしてください"
```

#### 依存関係の分析

```
"このモジュールがどこで使用されているか調べてください"
"循環参照がないか確認してください"
```

#### バグ調査

```
"エラーログから問題の原因を特定してください"
"パフォーマンスのボトルネックを見つけてください"
```

### 4.4 Git 連携

Claude Code は Git 操作を包括的にサポートしています。

```
"新しいブランチ feature/user-auth を作成してください"
"変更をステージングしてコミットしてください"
"プルリクエストを作成してください"
"最近のコミット履歴を確認してください"
```

---

## 5. スラッシュコマンド

スラッシュコマンドは `/` で始まる特殊なコマンドです。入力欄で `/` を入力すると、利用可能なコマンド一覧が表示されます。

### 5.1 基本コマンド

| コマンド | 機能 | 使用例 |
|---------|------|--------|
| `/help` | ヘルプを表示 | `/help` |
| `/clear` | 会話履歴をクリア | `/clear` |
| `/exit` | セッション終了 | `/exit` |
| `/compact` | 会話を要約してコンテキストを圧縮 | `/compact` |

### 5.2 設定・管理コマンド

| コマンド | 機能 | 使用例 |
|---------|------|--------|
| `/config` | 設定パネルを開く | `/config` |
| `/doctor` | インストール診断 | `/doctor` |
| `/hooks` | フック設定の管理 | `/hooks` |
| `/mcp` | MCP サーバー管理 | `/mcp` |
| `/ide` | IDE 統合の設定 | `/ide` |

### 5.3 情報表示コマンド

| コマンド | 機能 | 使用例 |
|---------|------|--------|
| `/cos` | コストと実行時間を表示 | `/cos` |
| `/tasks` | 実行中のタスクを表示 | `/tasks` |

### 5.4 カスタムコマンド

プロジェクト固有のカスタムコマンドを作成できます（詳細は「7.2 カスタムスラッシュコマンド」を参照）。

---

## 6. Hooks（フック）の基本

### 6.1 Hooks とは

**Hooks** は、Claude Code が特定のアクションを実行する際に、自動的に実行されるカスタムシェルコマンドです。

### 6.2 主要な Hook イベント

| Hook | タイミング | 用途例 |
|------|----------|--------|
| **PreToolUse** | ツール実行前 | セキュリティチェック、ファイルアクセス制限 |
| **PostToolUse** | ツール実行後 | ログ記録、自動フォーマット |
| **UserPromptSubmit** | ユーザー入力時 | プロンプト検証、機密情報チェック |
| **Stop** | セッション終了時 | クリーンアップ処理、状態保存 |

### 6.3 Hook の設定例

**設定ファイル**: `~/.claude/settings.json` または `.claude/settings.json`

#### 例1: .env ファイルへのアクセスを制限

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": ".*\\.env.*",
        "hooks": [
          {
            "type": "command",
            "command": "echo '警告: .envファイルへのアクセスを検出しました' && exit 1"
          }
        ]
      }
    ]
  }
}
```

#### 例2: ファイル編集後に自動フォーマット

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": ".*\\.(ts|js)$",
        "hooks": [
          {
            "type": "command",
            "command": "prettier --write ${TOOL_FILE_PATH}"
          }
        ]
      }
    ]
  }
}
```

### 6.4 セキュリティ上の注意

⚠️ **重要:**
- Hooks はあなたの現在の環境資格情報で実行されます
- 信頼できる Hook コードのみを登録してください
- 第三者の Hook を使用する前に必ずコードをレビューしてください

---

## 7. 便利な機能と Tips

### 7.1 CLAUDE.md ファイル

**CLAUDE.md** は、プロジェクト固有の文脈を Claude に伝えるための特殊なマークダウンファイルです。

#### 配置場所

- **プロジェクトルート**: `.claude/CLAUDE.md`（チームで共有）
- **ホームディレクトリ**: `~/.claude/CLAUDE.md`（個人の全プロジェクト共通）

#### 推奨する内容

```markdown
# プロジェクト情報

## 概要
このプロジェクトは、ユーザー管理システムを提供する Web アプリケーションです。

## 技術スタック
- Node.js 18+
- TypeScript 5.x
- React 18.x
- PostgreSQL 14+

## ディレクトリ構成
```
src/
├── components/    # React コンポーネント
├── hooks/         # カスタム React Hooks
├── utils/         # ユーティリティ関数
└── types/         # 型定義
```

## コード規約
- ESLint + Prettier で自動フォーマット
- 関数には JSDoc コメント必須
- テスト網羅率 80% 以上を目標

## 開発ワークフロー
1. 開発ブランチ: `feature/機能名` の形式
2. テスト実行: `npm test`
3. PR 作成時のコミットメッセージ形式: `[Type] 説明`

## よく使うコマンド
- `npm install` - 依存パッケージをインストール
- `npm run dev` - ローカル開発サーバーを起動
- `npm test` - テストを実行
- `npm run build` - プロダクションビルド
```

**💡 ベストプラクティス**: Claude Code 起動時に `/init` コマンドを使うと、プロジェクトを分析して CLAUDE.md を自動生成できます（カスタムスキルが利用可能な場合）。

### 7.2 カスタムスラッシュコマンド

プロジェクト固有のスラッシュコマンドを作成できます。

#### 作成方法

1. `.claude/commands/` ディレクトリを作成
2. マークダウンファイル（`.md`）でコマンドを定義

#### 例: テスト実行コマンド

**ファイル**: `.claude/commands/run-tests.md`

```markdown
# テストを実行し、結果をまとめてください

## 指示
以下の操作を順序通り実行してください：

1. `npm test` を実行してください
2. テストログを確認してください
3. 失敗したテストがあれば原因を分析してください
4. 修正案を提示してください
5. 全体のカバレッジを確認してください
```

#### 使用方法

```
user> /run-tests
```

### 7.3 セッション管理

#### セッション保存

Claude Code は長時間の作業を自動的に保存します。中断しても続きから再開できます。

```bash
# 前回のセッションを継続
claude -c
# または
claude --continue
```

#### コンテキスト圧縮

会話が長くなった場合、コンテキストを要約できます。

```
user> /compact
```

### 7.4 IDE 統合による効率化

#### VS Code

```bash
# VS Code の拡張機能マーケットプレイスで「Claude Code」を検索してインストール

# ショートカット
# Mac: Cmd + Esc
# Windows/Linux: Ctrl + Esc
```

#### JetBrains IDEs（IntelliJ IDEA、PyCharm など）

```bash
# IDE 内のプラグインマーケットプレイスで「Claude Code」を検索してインストール

# ショートカット
# Mac: Cmd + Esc
# Windows/Linux: Ctrl + Esc
```

### 7.5 MCP（Model Context Protocol）サーバー

MCP サーバーを使用すると、Claude Code の機能を大幅に拡張できます。

```bash
# MCP 設定画面を開く
claude /mcp
```

#### 人気の MCP サーバー例

- **GitHub MCP**: リポジトリ情報取得、Issue 管理
- **GitLab MCP**: GitLab 操作
- **Slack MCP**: Slack メッセージ送信
- **Notion MCP**: Notion データベースへのアクセス
- **Web Search MCP**: Web 検索機能

---

## 8. トラブルシューティング

### 8.1 インストールに関する問題

#### 問題: `claude` コマンドが見つからない

```bash
# インストール診断ツールを実行
claude /doctor

# コマンドのパスを確認
which claude

# Node.js のバージョンを確認（18 以上が必要）
node --version
```

**解決策:**
1. インストールスクリプトを再実行
2. `$PATH` に Claude のパスが含まれているか確認
3. WSL を使用している場合、Windows 側の npm ではなく Linux 側の npm を使用

### 8.2 認証に関する問題

#### 問題: API キーエラーが発生する

```
Error: Authentication failed
```

**解決策:**

```bash
# 認証情報をリセット
rm ~/.claude/auth.json

# Claude を再起動して再認証
claude
```

### 8.3 パフォーマンスに関する問題

#### 問題: 大規模プロジェクトで動作が遅い

**解決策:**

```bash
# 会話履歴をクリア
/clear

# より具体的な指示を与える
"src/components/Button.tsx だけを修正してください"

# コンテキストサイズを確認
/cos
```

### 8.4 ファイル編集がうまくいかない

#### 問題: 変更が反映されない

**確認項目:**
1. ファイルパスが正しいか
2. ファイルに書き込み権限があるか
3. `.gitignore` でファイルが無視されていないか

```bash
# ファイル権限を確認
ls -la <ファイルパス>

# Git のステータスを確認
git status
```

### 8.5 よくあるエラーと対策

| エラーメッセージ | 原因 | 対策 |
|----------------|------|------|
| `Permission denied` | ファイルへの権限が不足 | `chmod` でパーミッションを変更 |
| `Node.js version error` | Node.js 18 未満 | 最新版にアップグレード |
| `Network error` | インターネット接続の問題 | 接続を確認、ファイアウォール設定を確認 |
| `Out of memory` | コンテキストが大きすぎる | `/clear` でリセット |

### 8.6 ヘルプの入手方法

#### 公式ドキュメント
- [Claude Code 公式ドキュメント](https://code.claude.com/docs)

#### コミュニティリソース
- [GitHub Issues](https://github.com/anthropics/claude-code/issues)
- [Discord コミュニティ](https://anthropic.com/discord)

#### バグ報告

```bash
# セッション内でバグ報告
/bug

# または GitHub で直接報告
# https://github.com/anthropics/claude-code/issues
```

---

## 9. まとめと次のステップ

### 9.1 Claude Code を効果的に使う 3 つのポイント

#### 1. CLAUDE.md を最初に作成する

プロジェクトの文脈を明確にすることで、Claude の理解度が大幅に向上します。

#### 2. 段階的に複雑なタスクを与える

大きなリクエストは小さなステップに分割し、検証しながら進めましょう。

#### 3. Hooks とカスタムコマンドで自動化する

繰り返し実行するタスクはカスタムコマンド化すると、効率が劇的に改善します。

### 9.2 次のステップ

このガイドを読み終えたら、以下のステップに進みましょう：

1. **実際のプロジェクトで試す**
   - 小さなタスクから始める
   - ファイルの読み込みや簡単な編集を依頼する

2. **カスタムコマンドを作成する**
   - よく使う操作を `.claude/commands/` で自動化

3. **Hooks を設定する**
   - セキュリティやワークフロー改善に活用

4. **MCP サーバーと連携する**
   - GitHub、Slack などのサービスを統合

5. **SDK を活用する**
   - Python/TypeScript からプログラム的に Claude Code を利用

---

## 📖 参考資料

このガイドは以下の公式リソースを基に作成されました：

- [GitHub - Anthropic Claude Code](https://github.com/anthropics/claude-code)
- [Set up Claude Code - Claude Code Docs](https://code.claude.com/docs/en/setup)
- [Slash commands - Claude Code Docs](https://code.claude.com/docs/en/slash-commands)
- [Get started with Claude Code hooks - Claude Code Docs](https://code.claude.com/docs/en/hooks-guide)
- [Claude Code IDE integrations](https://medium.com/vibecodingpub/claude-code-ide-integrations-for-jetbrains-ides-and-vs-code-71023d27b86d)
- [Awesome Claude Code - GitHub](https://github.com/hesreallyhim/awesome-claude-code)
- [Extending Claude's capabilities with skills and MCP servers](https://claude.com/blog/extending-claude-capabilities-with-skills-mcp-servers)
- [Troubleshooting - Claude Code Docs](https://code.claude.com/docs/en/troubleshooting)
- [Using CLAUDE.MD files](https://claude.com/blog/using-claude-md-files)

---

**作成日**: 2026 年 1 月 13 日
**バージョン**: 1.0（初心者向けガイド）

このガイドが、Claude Code を使った開発の第一歩となることを願っています。Happy Coding! 🎉

# Claude Code Setup

## ローカル環境へのセットアップ
このセクションでは、Claude Codeをローカルマシンにインストールします。

**公式ドキュメント**: <https://code.claude.com/docs/en/quickstart>

## インストール手順 (Windows)

以下のコマンドをコマンドプロンプト（またはPowerShell）で実行してインストールします。

```cmd
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

※ Mac/Linux/WSLの場合は別のコマンドですが、今回はWindows環境のため上記を使用します。

## インストール後の初回実行

インストールが完了したら、ターミナルで以下のコマンドを実行して認証を行います。

```bash
claude
```

初回実行時に認証（ログイン）を求められるので、ブラウザの指示に従って完了させます。

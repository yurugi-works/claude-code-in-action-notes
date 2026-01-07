# Claude Code プロジェクト開始チェックリスト

新しいプロジェクトをClaude Codeで始める際に行うべき「キックオフ手順」のまとめです。
これらを最初に行うことで、AIが迷子にならず、かつコスト（トークン）を抑えて効率的に働けるようになります。

## 1. 冒険の書の作成 (Git Init)
最優先で行います。これを忘れると、AIが破壊的な変更をした時に戻せなくなります。
*   **コマンド:** `git init`
*   **目的:** 変更履歴の保存を開始する（セーブポイント作成）。

## 2. AIへの説明書作成 (CLAUDE.md)
「このプロジェクトはどういうルールで動くのか」を教えます。（ユーザーさんが言及された `cloud.md` はこれのことですね！）
*   **ファイル名:** `CLAUDE.md` (ルートディレクトリに作成)
*   **書くべき内容:**
    *   **Build/Run Commands:** アプリの起動やテストのコマンド（例: `npm run dev`）。
    *   **Coding Style:** "TypeScriptを使う", "コンポーネントは小さく作る" などのこだわり。
    *   **Architecture:** どのフォルダに何があるかの簡単な地図。

## 3. 立ち入り禁止区域の設定 (.claudeignore)
**【重要】** トークン節約のために必須です。AIに「読まなくていいファイル」を指定します。
*   **ファイル名:** `.claudeignore` (なければ `.gitignore` も参照されます)
*   **指定すべきもの:**
    *   `package-lock.json` (巨大すぎてトークンの無駄)
    *   `node_modules/` (ライブラリの塊。絶対に読ませてはいけない)
    *   `.next/` や `dist/` (自動生成されるビルド成果物)
    *   その他、画像素材や巨大なデータファイル。

### .claudeignore テンプレート例
これをコピペして使ってください。
```gitignore
# 依存関係（超巨大なので必須）
node_modules/
package-lock.json
yarn.lock
pnpm-lock.yaml

# ビルド成果物（AIが読む必要なし）
.next/
dist/
build/
out/

# 環境変数・秘密情報（念のため）
.env
.env.local

# その他、AIに見せなくていい巨大ファイル
*.png
*.jpg
*.mp4
*.pdf
```


## 4. 動作確認 (Initial Run)
AIに作業させる前に、そもそも人間が動かせるか確認します。
*   `npm install` (依存関係のインストール)
*   `npm run dev` (起動テスト)

---

## 理想的なスタート手順
```bash
# 1. フォルダを作る
mkdir my-new-project
cd my-new-project

# 2. アプリの雛形を作る (例: Next.js)
npx create-next-app@latest .

# 3. Gitを始める
git init

# 4. 説明書と無視リストを作る
touch CLAUDE.md .claudeignore

# 5. 初回コミット
git add .
git commit -m "Initial commit"
```
これで準備万端です！

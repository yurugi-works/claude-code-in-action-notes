# Anthropic Claude Code in Action - 学習記録

このリポジトリは、オンラインコース「**Anthropic Claude Code in Action**」の受講記録です。
非エンジニアが英語講座を視聴しながら、AIアシスタント（Antigravity）と共に日本語で整理・記録したものです。

## 📚 コース概要

| 項目 | 内容 |
|------|------|
| **コース名** | Claude Code in Action |
| **提供元** | Anthropic |
| **所要時間** | 約10時間 |
| **言語** | 英語（このリポジトリでは日本語訳付き） |

## 📁 フォルダ構成

```
anthropic_claude code in action/
├── 01_What_is_Claude_Code/       # Chapter 1: Claude Codeとは
│   ├── 01_Introduction/
│   ├── 02_Coding_assistant/
│   └── 03_Claude_Code_in_action/
│
├── 02_Getting_Hands_On/          # Chapter 2: ハンズオン実践
│   ├── 01_Claude_Code_setup/
│   ├── 02_Github_integration/
│   ├── 03_Adding_context/
│   ├── 04_Making_changes/
│   ├── 05_Controlling_context/
│   ├── 06_Custom_commands/
│   └── 07_MCP_servers/
│
├── 03_Hooks_and_the_SDK/         # Chapter 3: HooksとSDK
│   ├── 01_Introducing_hooks/
│   ├── 02_Defining_hooks/
│   ├── 03_Implementing_a_hook/
│   ├── 04_Gotchas_around_hooks/
│   ├── 05_Useful_hooks/
│   ├── 06_Another_useful_hook/
│   ├── 07_The_Claude_Code_SDK/
│   └── queries/                  # ハンズオン用サンプルプロジェクト
│
├── 04_Wrapping_up/               # Chapter 4: まとめ
│   ├── 01_Quiz_on_Claude_Code/
│   └── 02_Summary_and_next_steps/
│
├── _Resource/                    # 参考資料
│   └── course_notes_summary.md   # コース全体のサマリー
│
├── .rules                        # AI学習支援ルール
├── STUDY_WORKFLOW.md             # 学習ワークフロー
└── README.md                     # このファイル
```

## 📝 各フォルダの内容

各講義フォルダには以下のファイルが含まれています：

| ファイル | 内容 |
|----------|------|
| `transcript.md` | 講義動画の文字起こし（英語原文＋日本語訳） |
| `notes.md` | 講義内容のまとめ・要約 |
| `questions.md` | 学習中に生じた疑問とその回答（一部のフォルダのみ） |

## 🎯 学習のポイント

### Chapter 1: Claude Codeとは
- 言語モデルの基本的な制限（テキスト入出力のみ）
- ツールシステムによる外部連携

### Chapter 2: ハンズオン
- セットアップ、GitHub連携、コンテキスト管理
- カスタムコマンド、MCPサーバー

### Chapter 3: HooksとSDK（本コースの目玉）
- **Hooks**: ツール実行前後にカスタム処理を挟む仕組み
- **SDK**: PythonやTypeScriptからClaude Codeを呼び出す方法
- 実践: `.env`ファイルへのアクセスをブロックするセキュリティHook

### Chapter 4: まとめ
- 理解度確認クイズ
- 講師からの3つのアドバイス（Stay Updated / Experiment / Automate）

## 🔧 使い方

1. 各Chapterのフォルダを順番に読み進める
2. `notes.md` で概要を把握
3. 詳細は `transcript.md` で原文と翻訳を確認
4. 疑問点があれば `questions.md` を参照

## 📖 参考リンク

- [Claude Code 公式ドキュメント](https://docs.anthropic.com/en/docs/claude-code)
- [Anthropic 公式サイト](https://www.anthropic.com/)

## ⚠️ 注意事項

- このリポジトリは個人の学習記録であり、公式の翻訳ではありません
- 講義動画そのものは含まれていません（別途オンラインコースの受講が必要です）
- 一部の翻訳や解釈に誤りがある可能性があります

---

**学習期間**: 2026年1月
**作成者**: yurug + Antigravity (AI Assistant)

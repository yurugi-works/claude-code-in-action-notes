# 06. Another useful hook

## 概要
`PreToolUse` と `PostToolUse` 以外にも、様々な種類のHookが存在します。
また、Hook開発時に便利な「デバッグ用ヘルパーHook」のパターンを学びます。
※この講義には動画はなく、テキストのみです。

## 学習メモ

### 1. その他のHookタイプ一覧
| Hook名 | トリガータイミング |
|--------|-------------------|
| **Notification** | Claude Codeが通知を送信した時（ツール使用許可の要求や、60秒間アイドル状態の後）|
| **Stop** | Claude Codeが応答を完了した時 |
| **SubagentStop** | サブエージェント（UIでは「Task」として表示）が完了した時 |
| **PreCompact** | Compact操作（手動/自動）が発生する前 |
| **UserPromptSubmit** | ユーザーがプロンプトを送信した時、Claudeが処理する前 |
| **SessionStart** | セッションが開始または再開された時 |
| **SessionEnd** | セッションが終了した時 |

### 2. 注意点: stdinの入力構造がHookタイプによって異なる
*   Hookの種類（PreToolUse, PostToolUse, Stop など）によって、コマンドに渡される **stdin の JSON 構造が大きく変わります**。
*   さらに、`PreToolUse` や `PostToolUse` の場合は、呼び出された **ツールによって `tool_input` の中身も変わります**。

#### 例1: PostToolUse (TodoWrite ツール) の stdin
```json
{
  "session_id": "9ecf22fa-edf8-4332-ae85-b6d5456eda64",
  "transcript_path": "<path_to_transcript>",
  "hook_event_name": "PostToolUse",
  "tool_name": "TodoWrite",
  "tool_input": {
    "todos": [{ "content": "write a readme", "status": "pending", "priority": "medium", "id": "1" }]
  },
  "tool_response": {
    "oldTodos": [],
    "newTodos": [{ "content": "write a readme", "status": "pending", "priority": "medium", "id": "1" }]
  }
}
```

#### 例2: Stop Hook の stdin
```json
{
  "session_id": "af9f50b6-f042-4773-b3e2-c3a4814765ce",
  "transcript_path": "<path_to_transcript>",
  "hook_event_name": "Stop",
  "stop_hook_active": false
}
```

### 3. 解決策: デバッグ用ヘルパーHook
Hookを開発する際、「実際にどんなデータが渡ってくるのか」がわからないと困ります。
そこで、以下のような「ログ出力用ヘルパーHook」を設定すると便利です。

```json
"PostToolUse": [
  {
    "matcher": "*",
    "hooks": [
      {
        "type": "command",
        "command": "jq . > post-log.json"
      }
    ]
  }
]
```

*   **仕組み**: `jq .` でJSONを整形し、`post-log.json` ファイルに出力します。
*   **効果**: 実際にHookに渡される入力データを確認でき、本番のHookを書く際の参考になります。
*   **応用**: `PreToolUse`, `Stop` など、他のHookタイプでも同様のパターンが使えます。

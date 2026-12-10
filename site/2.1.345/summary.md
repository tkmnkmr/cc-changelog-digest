Claude Code v2.1.345、失敗したワークフローが再開可能に。sandbox 設定は要点検

1. /workflows で p を押すと、失敗・中断したワークフローを続きから再開できる
2. 不正な管理 sandbox 設定は無視されず起動停止も。auto mode の承認も厳格化
3. npm で半年前の版が入る問題や、MCP・プラグイン・フックの不具合を大量修正

今日やること
- 管理設定で sandbox を配る管理者 → claude doctor で不正な値がないか確認する
- auto mode で sandbox 自動許可に頼る人 → Bash の allow ルールを見直す
- Workforce Identity の管理者 → 更新前に IdP へリダイレクト先を登録する

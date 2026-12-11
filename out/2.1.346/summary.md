Claude Code v2.1.346、会話の不具合を大量修正。Linux sandbox と OTEL は要確認

1. Esc 後に次の指示が無視される、/rewind で会話が欠ける等の不具合を修正
2. Linux の sandbox はシステムの bwrap/socat を優先。OTEL は失敗が error に
3. macOS の sandbox で git clone やリポジトリ作成を許可できるように

今日やること
- Linux で独自の bwrap/socat を使う人 → 管理設定の bwrapPath / socatPath で指定する
- OTEL で失敗を監視している人 → error ステータス増加に備えダッシュボードを確認する
- claude mcp get の出力を読むスクリプトがある人 → [REDACTED] 前提に直す

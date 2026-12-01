Claude Code v2.1.334、1Mモデルの自動圧縮が約400Kで動くように

1. 1Mモデルの自動圧縮が約400K付近で動くように。窓の大きさは /config で確認・変更できる
2. /code-review が上位フォルダの REVIEW.md も読む。Code Mode の不具合もまとめて修正
3. 管理者配布の PostToolUse フックは、書き換えを使えないツールでエラーを返すように変更

今日やること
- 1Mモデルで長い会話を回す人 → /config の Auto-compact 窓を確認し、必要なら広げる
- 管理 PostToolUse フックで出力を書き換える人 → ツール本来の出力形式で返すよう直す
- SessionStart で動く mod の作者 → 2回呼ばれても問題ないか確認する

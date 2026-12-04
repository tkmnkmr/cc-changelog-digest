Claude Code v2.1.337、git アドレスでプラグイン即導入。claude -p は要確認

1. /plugin install に git アドレスを貼るだけで、プラグインをすぐ使えるようになった
2. 動作中のスキルを Desktop やクラウドでバックグラウンドに回せるようになった
3. claude -p は auto mode が確認できない操作で exit 1 に。CI は要確認

今日やること
- CI で claude -p・SDK を使う人 → auto mode 確認不可時の exit 1 に備える
- VS Code で提案差分を開く人 → 保存だけで編集が承認される点に注意

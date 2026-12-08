Claude Code v2.1.340、computer use が裏で動く。mv 確認と自前ランナーに注意

1. macOS 15 以降は computer use が裏で動き、作業中も Mac を使える
2. git 無応答時のハングや再開時のメッセージ欠落など、止まる・消える不具合を大量修正
3. accept edits は mv ごとに確認へ。自前ランナーは更新前に設定見直し

今日やること
- accept edits で定期・ヘッドレス実行する人 → Bash(mv *) の許可ルールを足す
- Self-hosted runner を使う人 → 更新前に managed-settings.json の不要な設定を消す
- Windows で skills を書く人 → バックスラッシュ2連続のコマンドを確認する

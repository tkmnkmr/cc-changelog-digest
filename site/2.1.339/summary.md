Claude Code v2.1.339、Haiku 5.5 がクラウド3社に。自前ランナーは更新前に要対応

1. Bedrock・Vertex・Foundry でも Haiku 5.5 が選べるようになった
2. 再開直後の二重送信・二重カウントなど、使用量を無駄にする不具合を修正
3. Self-hosted runner は設定の読み方が変わる。更新前に見直しが必要

今日やること
- Self-hosted runner を使う人 → 更新前に host の settings.json を整える
- disableRemoteControl を設定している人 → 戻すなら true の行を削除する
- auto mode を直結で使う人 → 入力を書き換える hook を見直す

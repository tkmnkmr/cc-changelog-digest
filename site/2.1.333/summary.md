Claude Code v2.1.333、/code-review が REVIEW.md に対応。10分ハング系も一掃

1. /code-review がリポジトリの REVIEW.md に沿ってレビューするようになった
2. git status や応答待ちで最大10分止まる不具合が、30秒ほどで先へ進むように
3. --allowedTools を複数の値で渡すと起動が止まる。1つの値にまとめる必要あり

今日やること
- --allowedTools を複数値で渡す人 → "Read,Edit" のように1値にまとめる
- /compact の出力を拾う mod 作者 → session.append 経由で判定する
- SDK で裏の処理を使う人 → 終了時に止まる点を確認。必要なら opt-out する

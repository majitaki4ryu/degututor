# CLAUDE.md

## チケット

- チケットの読み書きは `dg` で行う。`.git/deguboard/` を直接編集しない。
- 作業は `dg ticket claim <id>` で始め、PR の本文にチケットの ID（`t12` など）を書く。
- dg が操作を拒んだとき（`TRANSITION_REJECTED` か `REJECTED`）は、人にその操作をしてもらうか、どう抜けるかを選んでもらう。
- リリース: このリポジトリにはまだリリースの手順がない。Iteration を閉じる前に、リリースなしで閉じてよいかを人に確認する。

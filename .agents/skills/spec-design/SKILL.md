---
name: spec-design
description: 承認済みの要件から、設計（design.md）とタスク（tasks.md）の案を作り、設計のPRを出す。要件のPRがマージされたあとに使う。
---

# 設計とタスクの案を作る

- 入力：Issue番号
- 役割：計画
- 出力：`design.md` と `tasks.md`、設計のPR

## 手順

1. `docs/specs/<Issue番号>-<名前>/requirements.md` がmainにあることを確かめる。なければ、要件が未承認なので止まる
2. ブランチ `spec/<Issue番号>-<名前>-design` を作る
3. 要件と、関連する既存のコードを読む
4. `docs/templates/design.md` と `docs/templates/tasks.md` を、要件と同じフォルダにコピーする
5. 設計の各項目を埋める。ほかに考えられる案があれば、選ばなかった理由とともに書く
6. 設計を、1つのPRで終わる大きさのタスクに分ける。すべての受け入れ条件（`AC-n`）が、どれかのタスクに入っていることを確かめる
7. `requirements.md` の `status` を `design-approved` にする（このPRがマージされたときの状態）
8. コミットしてPRを出す。PRの本文には、人に判断してほしいことを書く
9. ここで止まる。人の承認なしに実装へ進まない

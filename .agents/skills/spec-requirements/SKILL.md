---
name: spec-requirements
description: GitHubのIssueから要件の案（requirements.md）を作り、要件のPRを出す。機能の追加・変更の最初の工程で使う。
---

# 要件の案を作る

- 入力：Issue番号
- 役割：計画
- 出力：`docs/specs/<Issue番号>-<名前>/requirements.md` と、要件のPR

## 手順

1. Issueを読む。関連する既存のコードと、承認済みの仕様（`docs/specs/`）を読む
2. ブランチ `spec/<Issue番号>-<名前>` を作る。`<名前>` は機能を表す英小文字とハイフンの短い名前にする
3. `docs/templates/requirements.md` を `docs/specs/<Issue番号>-<名前>/requirements.md` にコピーする
4. frontmatter の `issue` を埋める。`status` は `requirements-approved` にする（このPRがマージされたときの状態）
5. 各項目を埋める。受け入れ条件はEARS記法で書き、`AC-1` から番号を振る
6. 判断できないことは推測で埋めず、「未決事項」に書く
7. Issueに `small` ラベルが付いている場合は、`spec-design` の手順で設計とタスクも作り、同じPRに含める。`status` は `design-approved` にする
8. コミットしてPRを出す。PRの本文には、未決事項と、人に判断してほしいことを書く
9. ここで止まる。人の承認なしに設計へ進まない

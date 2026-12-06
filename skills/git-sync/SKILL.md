---
name: git-sync
description: "Check whether the current branch is up to date with its upstream, then fast-forward it (--check: check only)."
disable-model-invocation: true
---

Check whether the current branch is up to date with its upstream and bring it up to date. `$ARGUMENTS` may hold `--check`: report the state only and pull nothing. Do not create or switch branches, force anything, or discard local changes.

## Steps

1. `git rev-parse --abbrev-ref HEAD`, `git status --porcelain=v1 -b`. Stop and report on detached HEAD or an in-progress merge/rebase.
2. `git fetch --all --prune`.
3. No upstream → report and stop (suggest `/git-commit` to push with `-u`).
4. `git rev-list --left-right --count 'HEAD...@{u}'` (quote `@{u}` in PowerShell) → ahead A / behind B.
   - B = 0 → already up to date (mention A unpushed commits if any).
   - B > 0 and `--check` → do not pull; list the incoming commits (`git log --oneline 'HEAD..@{u}'`) and suggest `/git-sync` to take them.
   - A = 0, B > 0 → `git pull --ff-only`. If it refuses because of local changes, report the conflicting files and stop (do not stash or reset).
   - A > 0 and B > 0 (diverged) → do nothing; show both sides (`git log --oneline 'HEAD..@{u}'` and `'@{u}..HEAD'`) and ask the user whether to rebase or merge.
5. If the pull changed the `context` gitlink: `git submodule update --init --recursive`.

## Report (Japanese)

```
## 同期
- ブランチ: <branch> ← <upstream>
- 状態: 最新 / <N>コミット遅れ / 分岐あり（ローカル<A>・リモート<B>）
- 結果: 取り込みなし / <N>コミット取り込み（ff） / 確認のみ（--check） / 要判断 / 中断（<理由>）
- 取り込んだ（--check では未取り込みの）コミット: <short sha> <subject> ...（最大5件、残りは件数）
- 未プッシュ: <N>件 / なし
- サブモジュール: 更新 / 変化なし
```

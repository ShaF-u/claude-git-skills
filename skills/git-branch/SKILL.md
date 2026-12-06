---
name: git-branch
description: "Show branches and switch to one (or create a new one from the default branch)."
disable-model-invocation: true
argument-hint: "[<branch>] [-c <new-branch>]"
---

Show the repository's branches and switch the working tree to one. `$ARGUMENTS` may hold a branch name to switch to, or `-c <new-branch>` to create one.

Never delete, merge, rebase, reset, push, or force anything. Never stash, discard, or overwrite local changes. Never pass `--force` / `--discard-changes` to `git switch`.

## Steps

1. Check state: `git rev-parse --abbrev-ref HEAD`, `git status --porcelain=v1 -b`. If a merge/rebase/cherry-pick is in progress, report it and stop.
2. `git fetch --all --prune --quiet` (remote refs only).
3. Default branch: `git symbolic-ref --short refs/remotes/origin/HEAD` minus `origin/` (fallback `main`).
4. List branches:
   - Local: `git for-each-ref --sort=-committerdate refs/heads --format='%(HEAD)|%(refname:short)|%(upstream:short)|%(upstream:track)|%(committerdate:short)|%(subject)'`
   - Remote-only: `git for-each-ref --sort=-committerdate refs/remotes --format='%(symref)|%(refname:short)|%(committerdate:short)|%(subject)'`, skip rows whose first field is non-empty (`origin/HEAD`) and those with a local branch of the same name.
5. Decide the target:
   - `-c <new>` → create. If `<new>` already exists locally or on the remote, say so and stop.
   - `<branch>` given → that branch (local, or remote-only `origin/<branch>`). Unknown name → show the list and stop.
   - No arguments → show the list (Report format below) and ask which branch to switch to with AskUserQuestion: up to 4 options, most recent first, current branch excluded; the user can type another name or a new name via "Other". A new name means create.
   - Target equals the current branch → report "already on it" and stop.
6. Switch:
   - Local branch: `git switch <branch>`.
   - Remote-only: `git switch --track origin/<branch>`.
   - Create: start from the latest default branch. `git switch --no-track -c <new> origin/<default>` (do not track the default branch; `/git-commit` sets the upstream with `-u` on first push).
   If `git switch` refuses because uncommitted changes would be overwritten, report the files and stop. Suggest `/git-commit` first; do not stash.
7. After switching to an existing branch with an upstream, report ahead/behind from `git rev-list --left-right --count 'HEAD...@{u}'` (quote `@{u}` in PowerShell). If behind and not ahead, suggest `/git-sync`; do not pull.

## Report (Japanese)

List (step 5, no arguments):

```
## ブランチ（既定: <default>、現在: <branch>）
| | ブランチ | 状態 | 最終コミット | 内容 |
|---|---|---|---|---|
| * | main | 同期済み / ↑2 ↓1 / 追跡なし / リモートのみ | 2026-10-19 | <subject> |
- 未コミット: <N>件 / なし
```

After switching:

```
## 切り替え
- <from> → <to>（既存 / リモートから作成 / 新規: <default> から）
- 状態: 同期済み / ↑A ↓B / 追跡なし（初回 push は /git-commit）
- 持ち越した未コミット変更: <N>件 / なし
```

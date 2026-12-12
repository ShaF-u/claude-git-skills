# claude-git-skills

Git 操作用の Claude Code スキル。手動起動専用（`disable-model-invocation: true`）なので、勝手にコミット・プッシュされない。

| コマンド | 内容 |
|---|---|
| `/git-commit [ヒント] [--no-push]` | ドキュメントを同期してから全変更をコミットし、プッシュ |
| `/git-branch [<ブランチ>] [-c <新ブランチ>]` | ブランチを表示して切り替え（引数なしなら一覧から選ぶ。`-c` で既定ブランチの最新から新規作成） |
| `/git-branches [--offline]` | ローカル・リモートのブランチ一覧と追跡状態、stash、worktree |
| `/git-sync [--check]` | 上流から fetch して最新か確認し、遅れていれば fast-forward で取り込む（サブモジュールも更新）。`--check` は確認だけ |
| `/handoff [メモ]` | 別の PC で続けるため、`.handoff/HANDOFF.md` に引き継ぎ（完了・残り・保留・次の一手）を書いて全変更をコミットし、プッシュ |
| `/pickup [ヒント]` | 引き継ぎメモ・git の状態・TODO から現在地を示し、未完了タスクの続きを再開 |

別の PC へ作業を移すときは、今の PC で `/handoff`、別の PC で `/git-sync` → `/pickup`。

ブランチの作成・切替は `/git-branch` だけが行う。削除・force push・stash はどのコマンドもしない。

## インストール

```
claude plugin marketplace add ShaF-u/claude-git-skills
claude plugin install git-skills@git-skills
```

コマンドは `/git-skills:git-commit` の形になる（`/git-commit` と打てば補完される）。

元は `ShaF-u/claude-spec-kit` に入っていたもの（03f466a で分離）。

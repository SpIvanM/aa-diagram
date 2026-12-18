# GitHub Sync Protocol

[Русская версия](AGENTS_RU.md)

- Treat GitHub `origin/main` as source of truth, never local copy.
- Run `git fetch origin` before starting every task.
- If `origin/main` is ahead, run `git pull --rebase` before editing.
- Stash uncommitted local changes before pulling; reapply them afterwards.
- Run `git pull --rebase` again immediately before every push.
- Push each verified commit to `origin` immediately.
- Resolve rebase conflicts preserving remote changes, then reapply yours.
- ‼ Editing on top of a stale local copy is strictly prohibited.
- ‼ Force-pushing or rewriting `origin/main` history is strictly prohibited.

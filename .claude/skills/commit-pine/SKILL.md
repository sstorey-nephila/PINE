---
name: commit-pine
description: Commit changes in the PINE repo as a scoped Conventional Commit with LF line endings. Never push or add a remote unless explicitly asked. Use to commit strategy/doc changes in this repo.
---

# commit-pine

Commit the working changes in the `PINE` repo (`C:\BMADevelopment\Git\PINE`) cleanly and safely.

## Rules
- **Conventional Commit** subject, scoped to the change type: `feat`, `fix`, `refactor`, `docs`,
  `chore`. Examples: `feat: add ADX slope filter`, `docs: clarify lock mechanics`,
  `fix: guard na ovVWAP in bias`.
- **LF line endings** are enforced by `.gitattributes` — do not change that. `*.zip` stays ignored.
- **Never push, never add a remote** unless the user explicitly asks. This repo is local-only by design.
- End the commit message body with the Co-Authored-By trailer:
  `Co-Authored-By: Claude Opus 4.8 (1M context) <noreply@anthropic.com>`

## Steps
1. Run `git status --short` and `git diff --stat` to review what's staged/unstaged.
2. If a strategy file changed and docs weren't updated, prompt to run `/sync-docs` first.
3. `git add -A` (or stage the intended subset).
4. Commit with a Conventional subject + a short body explaining *why*, plus the trailer above.
5. Show `git log --oneline -3` and confirm the working tree is clean.
6. **Do not push.** If the user wants it published, that's a separate explicit step (set remote + push).

## Note
Most "always" rules for this repo live in the root `CLAUDE.md`; this skill just makes the commit step
repeatable and keeps the no-push / LF / conventional discipline consistent.

---
name: portal-task
description: Safely implement one scoped Gruppo Visconti Portal issue from investigation through tests and review.
---

# Portal task workflow

1. Confirm the current branch is `feat/portal-stabilization` or a task branch based on it. Stop if on `main` or if the working tree has unrelated changes.
2. Read the referenced GitHub issue and identify its acceptance criteria.
3. Trace the relevant UI, API, data-access layer, schema, and migrations before editing.
4. Summarize the plan and risks. Keep the scope to one issue.
5. Implement a minimal, maintainable change. Do not combine unrelated refactors.
6. Add tests, including negative authorization tests when access is involved.
7. Run the relevant scripts that exist in `package.json`; inspect actual output.
8. Review `git diff`, `git status`, and changed SQL for accidental data loss, secrets, broad grants, missing RLS, or unrelated edits.
9. Report files changed, behavior changed, checks run, results, and remaining risks.
10. Commit only after checks pass. Do not merge or deploy.

Stop and ask for review before any destructive migration, production operation, secret rotation, external user access, or scope expansion.

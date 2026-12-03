---
name: release-check
description: Run the Gruppo Visconti Portal pre-release verification checklist without deploying or changing production.
---

# Release verification

1. Confirm branch, clean working tree, and target commit.
2. Inspect package scripts and runtime versions; run only defined checks.
3. Run unit/integration tests and production build; record exact commands and results.
4. Validate clean database migration and upgrade migration on disposable non-production databases.
5. Run authorization matrix: anonymous, employee with access, employee without access, project manager, administrator.
6. Verify private document upload/download access.
7. Check logs and responses for secret leakage.
8. Review backup and restore evidence; do not initiate a production restore.
9. Review all changed files and migration SQL.
10. Produce a go/no-go report listing passed checks, failed checks, untested items, and residual risks.

Do not deploy, merge, or modify production as part of this skill. A build passing alone is not a release approval.

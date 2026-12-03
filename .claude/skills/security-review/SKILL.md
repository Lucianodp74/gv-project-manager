---
name: security-review
description: Review authentication, authorization, Supabase RLS, API routes, and document storage for the internal portal.
---

# Security review workflow

Review the complete request path: UI, route handler/server action, Supabase client, SQL grants, RLS policies, views/functions, and Storage policies.

## Required checks
- Unauthenticated requests are denied.
- Every protected route verifies a real server-side session.
- Roles are loaded from trusted server-side data, not accepted from request bodies or client state.
- Project membership is checked on every project-scoped read and write.
- Admin-only actions are enforced server-side.
- SQL grants are least-privilege and RLS is enabled on exposed tables.
- Views and RPC functions do not bypass intended row restrictions.
- Storage buckets are private and both upload/download access is authorized.
- Errors fail closed and do not leak secrets or sensitive record contents.
- Tests cover anonymous, unauthorized project member, authorized employee, project manager, and administrator cases.

## Reporting
For each finding report severity, exact file/table/policy, exploit preconditions, impact, and a concrete remediation. Distinguish confirmed vulnerabilities from unverified risks. Never claim a fix is effective without a test or a clear verification method.

Never use production credentials or modify production data during review.

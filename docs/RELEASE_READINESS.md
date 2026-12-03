# Gruppo Visconti Portal — release readiness

Status: in progress  
Audit baseline: `main` at `bc03f370945c007670e8a21f5b40dd7ed9959c69`  
Working branch: `feat/portal-stabilization`

## Product scope

The first production release is an internal-only project and activity manager for administrators and employees. Wind Photo Survey is out of scope. ASK FER remains a separate specialist service and is not a dependency for this release.

The existing application already contains a substantial operational surface: project dashboard, project records, tasks, team members, deadlines, connection workflows, meetings, document links, and project-specific operational data. The work is primarily consolidation, security, reliability, and release engineering rather than a greenfield rewrite.

## Verified blockers

### P0 — identity and authorization

- `sql/01_schema.sql` enables RLS on `projects`, `tasks`, and `payments`, but also grants unrestricted `authenticated` access and full anonymous CRUD policies. This is incompatible with an internal-only application.
- The V2 migrations add operational tables such as team members, project memberships, assignments, authority items/requests, decisions, meetings, and meeting items. Their access policies must be audited and made explicit.
- `app/api/visconti-projects/route.js` accepts project creation and status updates without checking a signed-in user or role.
- `app/api/visconti-documents/route.js`, `app/api/visconti-work/tasks/route.js`, `app/api/visconti-work/team-members/route.js`, `app/api/visconti-work/meetings/route.js`, and connection workflow handlers perform database operations without visible server-side session authorization.
- A publishable Supabase key is not a secret. The defect is that the current APIs rely on it without a verified user session and rely on permissive database policies. Never expose a Supabase secret/service-role key to the browser.

Acceptance criteria:
- No anonymous access to business tables, views, storage objects, or application APIs.
- Every server API validates the Supabase session and enforces a role/permission.
- Admin-only operations are explicitly restricted.
- Employee access is restricted to internal users and permitted projects.
- RLS is enabled and tested on every exposed table and view; SQL grants are least-privilege.
- Storage is private and authorization is checked on reads and writes.

### P0 — database migration integrity

- The README lists only migrations 01–03, while the repository contains migrations through at least 11.
- Migration 04 uses non-idempotent named constraints in places; repeated execution can fail.
- Later migrations depend on earlier tables and functions. A clean database replay and an upgrade from the current deployed schema both need to be tested.
- Seed records in the initial schema are example data and must be clearly separated from production business records.

Acceptance criteria:
- One authoritative migration order is documented.
- A fresh database can be created from zero.
- An existing database can be upgraded without destructive changes.
- Constraints, indexes, views, triggers, and foreign keys are validated.
- Seed/demo data cannot be mistaken for production data.

### P1 — application architecture and correctness

- `components/ProjectManager.jsx` is approximately 99 KB and combines a large amount of interface and application logic.
- The App Router home page redirects to `/visconti-work`; the active experience is the V2 control tower.
- Several API route handlers duplicate raw Supabase REST plumbing and use inconsistent environment-variable fallbacks.
- The data-access layer often catches query failures and substitutes empty arrays. The UI must distinguish an empty result from a failed database connection.
- Team directory records (`team_members`) are not the same thing as authenticated accounts. The product needs an explicit mapping between internal profiles and Supabase Auth users.

Acceptance criteria:
- Shared server-side database and authorization helpers replace duplicated request plumbing.
- Data errors are visible and actionable, not silently represented as empty business data.
- Internal accounts and team-member records have a deliberate, documented relationship.
- Main workflows have clear loading, empty, success, and error states.

### P1 — test and release engineering

- `package.json` currently has only `dev`, `build`, and `start`; no lint or test scripts are defined.
- The repository does not yet provide a verified automated release gate.
- The main branch is currently unprotected.

Acceptance criteria:
- Add reproducible lint, unit, integration, and production-build checks.
- Add CI for pull requests.
- Require successful checks before merging to main.
- Document environment variables and deployment/rollback steps.
- Verify backup and restore before production use.

## Delivery sequence

1. **Security foundation:** install and configure server-side Supabase Auth, define internal profiles and roles, centralize session checks, deny anonymous access, and write RLS policies.
2. **API hardening:** protect every API route, validate payloads, enforce role checks, standardize error responses, and remove hardcoded project URL/key fallbacks.
3. **Database integrity:** consolidate migration ordering, make migrations safely repeatable where appropriate, validate fresh install and upgrade paths.
4. **Core product:** verify project CRUD, internal team membership, task assignment/status/priority/deadline, milestones, comments, document links, and activity history end-to-end.
5. **Dashboard and UX:** reconcile dashboard metrics with source records; add reliable search/filtering and responsive states.
6. **Quality gates:** add lint/type/test/build checks and CI; resolve failures.
7. **Release:** staging acceptance, role-based test matrix, backup/restore test, production configuration, controlled rollout.

## Explicit non-goals for this release

- Wind Photo Survey.
- Direct access for external consultants, suppliers, or professionals.
- ASK FER GIS/scouting features inside the portal.
- Financial accounting or payment execution.
- Destructive database cleanup or migration of live data without a verified backup and approved migration plan.

## Test matrix required before release

| Actor | Project read | Project write | Task update | User/role admin |
|---|---|---|---|---|
| Anonymous | Denied | Denied | Denied | Denied |
| Employee assigned to project | Allowed | By permission | Assigned/allowed tasks | Denied |
| Employee not assigned to project | Denied | Denied | Denied | Denied |
| Project manager | Assigned projects | Assigned projects | Assigned projects | Denied |
| Administrator | All | All | All | Allowed |

## Current implementation status

This document records repository findings and release criteria. It does not claim that the security, database, test, or deployment work has been completed. No production database has been changed by this branch.

# SafeFlow Phase Acceptance Gates

This document defines pass/fail gates for delivery phases. A phase is complete only when every pass check is true and no fail trigger is present.

## Phase 1 — Scaffold + Auth + Migrations

### Pass Checks

- Repository has backend and frontend project scaffolds with repeatable local startup commands.
- Auth is implemented with session identity available to backend handlers.
- Initial database migrations run cleanly from empty database and are reversible.
- `DATABASE_URL` is the only required database connection variable.
- CI runs and reports success on the default branch.
- At least one smoke test validates authenticated request to a protected endpoint.

### Fail Triggers

- Manual database edits are required outside migrations.
- Authenticated routes can be called without identity context.
- Startup requires undocumented local hacks.

## Phase 2 — Requests + Intake

### Pass Checks

- User can create, view, and update requests with stable IDs.
- Intake supports at least one structured template pack payload.
- Request status lifecycle is enforced (e.g., new, planned, awaiting_approval, completed, failed).
- Validation errors are clear and returned with actionable messages.
- Audit event is created for request creation and each state change.
- Tests cover request CRUD + validation paths.

### Fail Triggers

- Requests can skip invalid state transitions.
- Intake accepts malformed payloads silently.
- State changes occur without audit entries.

## Phase 3 — Extract/Draft/Approvals

### Pass Checks

- System generates action drafts from request input for at least one template in each pack.
- Approval queue lists pending decisions with impact summary.
- One-tap approve/deny works from Today page and updates request state.
- Execution remains blocked until explicit approval is recorded.
- Audit captures draft generation, approval decisions, and actor identity.
- Tests cover approve, deny, and blocked-without-approval flows.

### Fail Triggers

- Any external action can execute without approval.
- Approval actions are ambiguous (missing impact/context).
- Draft generation mutates original request data unexpectedly.

## Phase 4 — Execution + Replay + Export

### Pass Checks

- Approved actions execute through a single controlled pipeline.
- Every pipeline step writes an audit log entry with timestamp and outcome.
- Kill switch immediately prevents new external executions.
- Replay mode can re-run from a selected checkpoint while preserving prior run history.
- Export provides complete audit/run data in JSON or CSV.
- Failure handling records retriable vs terminal error outcomes.

### Fail Triggers

- Pipeline steps execute without audit logs.
- Replay overwrites original run history.
- Kill switch does not block new external actions.

## Phase 5 — Production Packaging

### Pass Checks

- Production build artifacts are reproducible from CI.
- Environment variable contract is documented (`DATABASE_URL`, auth secrets, runtime flags).
- Healthcheck and readiness endpoints exist and are monitored in deployment config.
- Structured logging and error reporting are enabled in production profile.
- Backup and restore procedure for Postgres is documented and tested once.
- Runbook exists for incident response: kill switch, rollback, replay, export.

### Fail Triggers

- Deployment requires manual, undocumented configuration steps.
- Production incidents cannot be audited end-to-end.
- Backup restore path is untested.


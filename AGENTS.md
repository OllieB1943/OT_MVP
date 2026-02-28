# SafeFlow Agent Operating Rules

This repository is for SafeFlow. Work must optimize for reliability, auditability, and safe autonomous execution.

## Required Working Rules

1. Always scan the repository before editing files.
2. Keep diffs small, incremental, and easy to review.
3. Never leave placeholder UI.
4. If a button exists, it must work end-to-end or be removed.
5. Default safety rule: no external actions without explicit approval.
6. Every pipeline step must write an audit log entry.
7. Always run relevant tests/build checks after changes.
8. Prefer boring, reliable implementations over clever ones.
9. Support `DATABASE_URL` configuration so Postgres works later.

## Safety and Audit Defaults

- Treat all outbound operations (email, API calls, file exports, webhooks, third-party writes) as external actions.
- Require a recorded approval reference before any external action executes.
- Audit logs must be append-only and include: timestamp, actor, request ID, step name, inputs summary, decision, and result.
- Fail closed: if approval state is unknown, do not execute.

## Delivery Standards

- Do not scaffold speculative architecture.
- Do not merge partially wired flows that look complete but are non-functional.
- Keep naming explicit and operational (`request`, `action`, `approval`, `audit_event`, `replay_run`).
- Favor deterministic behavior and idempotent operations.


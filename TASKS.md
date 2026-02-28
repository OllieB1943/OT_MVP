# SafeFlow Prioritized Backlog (Phase 0 Planning)

Each task is intentionally small (under 2 hours), ordered by dependency, and tied to a delivery phase.

| ID | Phase | Task | Est. | Depends On | Done When |
|---|---|---|---|---|---|
| T01 | Phase 1 | Initialize backend project skeleton and base config | 90m | None | Backend starts with one command and has env loading |
| T02 | Phase 1 | Initialize frontend project skeleton and base routing shell | 90m | None | Frontend starts with one command and has route scaffolding |
| T03 | Phase 1 | Add auth provider integration and session middleware | 120m | T01 | Authenticated identity available in backend request context |
| T04 | Phase 1 | Create initial migration set (users, requests, audit_events, approvals, runs) | 120m | T01 | Migrations up/down clean on empty DB via `DATABASE_URL` |
| T05 | Phase 2 | Implement request model + repository with lifecycle enum | 90m | T04 | Request persistence works with valid status transitions |
| T06 | Phase 2 | Add `POST /requests` intake endpoint with schema validation | 90m | T05 | Invalid input returns clear errors; valid creates request |
| T07 | Phase 2 | Add `GET /requests/:id` and `GET /requests` listing endpoints | 60m | T05 | Requests are retrievable by ID and list filters |
| T08 | Phase 2 | Write audit-event helper and log request create/state changes | 75m | T05 | Every request mutation writes audit record |
| T09 | Phase 3 | Build draft action extractor for Personal Admin template | 120m | T06 | Request input produces deterministic action draft set |
| T10 | Phase 3 | Add Creator/Client Comms extractor variant | 90m | T09 | Second pack generates valid drafts from template input |
| T11 | Phase 3 | Add Small Team Ops extractor variant | 90m | T09 | Third pack generates valid drafts from template input |
| T12 | Phase 3 | Implement approvals table + approve/deny endpoints | 120m | T04, T09 | Approval decisions persist with actor and timestamp |
| T13 | Phase 3 | Build Today page blocked-outcomes + one-tap approvals UI | 120m | T02, T12 | Approvals can be actioned from Today in one interaction |
| T14 | Phase 4 | Implement execution runner that only consumes approved actions | 120m | T12 | Unapproved actions are hard-blocked, approved actions execute |
| T15 | Phase 4 | Add pipeline step audit logging in runner | 90m | T14 | Each step logs start/end/outcome and links to run ID |
| T16 | Phase 4 | Implement global kill switch state + enforcement guard | 75m | T14 | When enabled, external execution attempts are refused |
| T17 | Phase 4 | Implement replay-from-checkpoint API and run linkage | 120m | T14, T15 | Replay creates new run linked to source without overwrite |
| T18 | Phase 4 | Add JSON/CSV export endpoint for audit + runs | 90m | T15 | Export returns complete records for selected scope |
| T19 | Phase 5 | Add health/readiness endpoints and deployment env contract docs | 90m | T01, T14 | Endpoints and env contract documented and testable |
| T20 | Phase 5 | Add production runbook (kill switch, rollback, replay, export) | 90m | T16, T17, T18 | Incident playbook exists and is executable by operator |

## Notes

- Priority order is strict for dependency safety.
- If a task exceeds 2 hours in execution, split it before implementation.
- Shipping value fast means completing vertical slices through approval + audit, not only UI breadth.


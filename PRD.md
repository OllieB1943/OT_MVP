# SafeFlow Product Requirements (Phase 0 Definition)

## Product Summary

SafeFlow is an outcomes-first request automation system for people and small teams that need work to move forward safely, quickly, and with full accountability.

SafeFlow turns messy inbound requests into governed execution through a consistent flow:

**Requests -> Actions -> Approvals -> Audit -> Replay**

The product is designed to help users ship meaningful outcomes each day without losing control of risk, context, or decision history.

## Problem Statement

Most request workflows fail in one of two ways:

- They are manual and slow (copy/paste work, message chasing, no clear status).
- They are automated but unsafe (actions fire without review, poor traceability, hard to debug failures).

Users need a middle path: fast automation with human checkpoints, visible daily impact, and confidence that every action can be explained, approved, and replayed.

## Core Concept

SafeFlow processes work as a typed pipeline:

1. **Request**: A user goal or inbound message enters the system.
2. **Action Plan**: The system proposes concrete next actions.
3. **Approval**: High-impact or external actions require one-tap approval.
4. **Audit**: Every decision and step is logged.
5. **Replay**: Any run can be replayed from a selected checkpoint for recovery or learning.

This core loop is the product. Features that do not strengthen this loop are out of scope for v1.

## UX Principle: Outcomes First

The main screen is **Today**, not an inbox.

Today answers:

- What outcomes are already completed today?
- What outcomes are blocked waiting for approval?
- What outcomes are at risk and why?
- What is the next highest-value action?

Inbox-like request lists remain available, but secondary. Users should feel progress and control first, triage second.

## Template Packs (Launch Set)

SafeFlow ships with three practical starter packs:

1. **Personal Admin**
   - Bills, scheduling, follow-ups, form filling, personal task loops.
2. **Creator / Client Comms**
   - Lead intake, draft replies, revision cycles, publishing checklists.
3. **Small Team Ops**
   - Shared request queue, approval routing, handoff tracking, execution logs.

Template packs provide structured request schemas, default action plans, and approval policies so users get value quickly without heavy setup.

## Non-Negotiables

1. **Kill switch**
   - Global and workspace-level stop control that halts external execution immediately.
2. **Audit trail**
   - Immutable event log for all steps, decisions, and operator interventions.
3. **One-tap approvals**
   - Approve/deny with minimal friction and clear impact preview.
4. **Replay mode**
   - Re-run from a chosen checkpoint with preserved history and new run linkage.

If any of these are missing, v1 is not shippable.

## MVP Scope (v1)

### In Scope

- Authenticated workspace with user identity on all changes.
- Request intake (manual entry + simple structured import).
- Action extraction and draft generation for common templates.
- Approval queue with one-tap approve/deny.
- Execution engine for approved actions only.
- Audit timeline per request/run.
- Replay mode for failed or changed runs.
- Basic export (JSON/CSV) of audit and run history.
- Safety defaults: no external execution without approval.

### Explicitly Out of Scope (Not in v1)

- Full no-code workflow builder.
- Advanced ML model tuning or custom model hosting.
- Multi-region/high-availability architecture.
- Marketplace/ecosystem integrations at scale.
- Complex RBAC hierarchy beyond core roles.
- Mobile-native apps.
- Real-time collaborative editing.
- Billing/subscription monetization.

## Success Criteria for MVP

- A new user can complete one end-to-end approved run from template in under 15 minutes.
- 100% of externally executed actions have linked approval and audit records.
- Replay restores failed runs without manual state patching.
- Today view surfaces actionable outcomes with fewer than 3 clicks to approve blocked high-priority items.

## Risks and Guardrails

- **Risk: Over-automation early**
  - Guardrail: fail-closed approval policy and kill switch.
- **Risk: Operational opacity**
  - Guardrail: mandatory audit event per pipeline step.
- **Risk: Scope creep**
  - Guardrail: strict v1 out-of-scope list and phase gates.

SafeFlow v1 succeeds by being trusted, understandable, and useful every day, not by being feature-dense.


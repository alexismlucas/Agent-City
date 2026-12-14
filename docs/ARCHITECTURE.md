# Architecture - Proposed, Not Yet Approved

## Minimal candidate
React + TypeScript + Tailwind frontend; TypeScript backend; managed PostgreSQL; managed authentication; server-side secrets; durable background jobs; one LLM provider adapter and one approved read-only connector; deploy using selected builder/host. Source controlled and exportable.

## Runtime flow
Authenticated request -> validate agent version, budgets, tools and credentials -> durable job -> provider/tool calls -> redacted event log -> result or approval wait -> resume/reject -> persisted status.

## Storage
users, workspaces, agents, agent_versions, templates, integrations (credential references only), tasks, runs, run_events, approvals, rewards, cosmetics, agent_cosmetics. Add migrations, audit records, indexes and retention policy.

## Design decisions pending
Builder comparison, hosting, queue implementation, auth vendor, provider/model, connector, backups, cost limits. Do not lock vendors until Phase 0 review. Evaluate Replit Agent and Lovable with the same small real workflow if feasible; avoid adding n8n unless needed.

## Reliability
Idempotency keys, bounded retries, timeouts, dead-letter/error handling, durable pause state, explicit cancellation semantics and usage caps.

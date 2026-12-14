# Security Requirements

- Authenticate users; authorize every workspace, agent, run, approval and connector request server-side.
- Least-privilege tool/data scopes; treat external content as untrusted against prompt injection.
- Never store plaintext API keys in frontend, prompts, tables or logs. Use secret manager and credential references.
- Require human approval by default for messages, deletion, publication, spending and permission changes. Persist decision and verify approver identity.
- Per-run/monthly budgets, rate limits, timeouts, bounded retries and duplicate-run prevention.
- Redact logs, control retention, support export/delete, document connector consent and recovery/backup.
- Pause must disable new triggers; define behavior of already-running tasks and cancellation.
- Test cross-workspace isolation before any multiuser launch. No public deployment or live sensitive integration without founder approval.

# Agent City Project Blueprint - Reference Summary

**Source:** User's original `Agent_City_Project_Blueprint.md`, version 1.0, December 13, 2026. This packaged summary preserves its major requirements; consult the original OneDrive document if exact source wording or further nuance is needed.

## Vision
Original independently branded gamified AI-agent management application. Seven areas: Campus plus Workshop, Hire Center, Main Office, Hotel, Mall, Town Hall. Owner is nontechnical. Real agent execution must never be confused with simulation.

## Goals
Natural-language agent creation; truthful visual activity; human control over permissions, budgets, schedules and approvals; templates; auditable rewards; personal-first with future expansion possible.

## User journeys
1. Workshop job description -> AI-generated editable draft -> credentials/permissions review -> real test -> explicit deploy -> Main Office run and logs.
2. Hire Center template -> Workshop editable draft -> test/deploy.
3. Main Office run -> monitor -> gated approval/rejection -> output -> Town Hall verified scoring.
4. Main Office pause -> backend disables new triggers -> Hotel -> explicit resume.
5. Verified run -> reward event -> Town Hall -> Mall cosmetic unlock/equip.

## Core constraints
Original 2.5D isometric design, responsive accessible list alternative, live database-derived counts, server-side authentication and authorization, persistent runs/events, secure secrets, limited tools, prompt-injection defenses, budgets, retries and cancellation semantics. No copied proprietary art or branding.

## Suggested initial data entities
users, workspaces, agents, agent_versions, templates, integrations, tasks, runs, run_events, approvals, rewards, cosmetics, agent_cosmetics. Use migrations and audit trails.

## Initial exclusions
Unsupervised sensitive/financial/legal actions; full 3D engine; paid public marketplace; enterprise compliance and multi-tenant billing.

## Open decisions
Personal vs SaaS, first agent, first integration, budget, hosting/ownership, branding, sensitive data. Defaults: personal MVP, read-only research/summarization agent, human approval for side effects, modest limits, exportable code.

## Original proposed scoring (not verified external facts)
+10 validated successful run with anti-spam cap; +25 human-accepted useful output; +50 first deployment; +50 tested approved capability. No rewards for failed/duplicate/meaningless runs. Exact rules remain editable.

## Definition of done
Founder signs in, creates/installs, configures, tests, deploys, runs, inspects, approves/rejects, pauses/resumes a real agent and navigates all seven areas without writing code.

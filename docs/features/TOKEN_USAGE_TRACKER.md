# Agent City - Token & Credit Usage Tracker

## Milestone
Phase 0.5 - Founder Portal

## Objective
Provide transparent tracking of AI development
costs and Agent City operating expenses.

## Core Requirements

### Development Costs
- Track AI builder spending.
- Track costs by development milestone.
- Record checkpoint costs when available.
- Track development spending over time.

### Token Analytics
- Record input tokens.
- Record output tokens.
- Record cached tokens when available.
- Identify the model and provider.
- Track usage by task and agent.

### Cost Tracking
- Calculate costs using applicable model rates.
- Prefer provider-reported actual charges.
- Separate estimated and confirmed costs.
- Track daily and monthly expenses.

### Budget Controls
- Allow the founder to set a monthly budget.
- Warn at 50%, 75%, and 90%.
- Enforce limits where technically supported.
- Identify services without enforceable limits.

### Reporting
- Daily spending summary.
- Monthly spending summary.
- Spending by provider.
- Spending by milestone.
- Cost per successful task.
- Historical usage trends.

## Data Integrity
- Never fabricate token counts.
- Never fabricate costs.
- Mark estimated values clearly.
- Display unavailable data as unavailable.
- Avoid double-counting provider charges.
- Reconcile recorded costs with provider reports.

## Security
- Store provider credentials server-side.
- Restrict financial reports to administrators.
- Never expose API keys in the browser.

## Implementation Strategy
1. Build a basic dashboard.
2. Record available billing data.
3. Integrate supported provider reporting APIs.
4. Add automatic usage collection.
5. Implement budget alerts.
6. Verify totals against provider dashboards.

## Acceptance Criteria
The founder can identify:
- How much AI development has cost.
- How much deployed agents have cost.
- Which models consume the most tokens.
- Which milestones are most expensive.
- Whether spending is approaching the budget.
- Which figures are actual versus estimated.

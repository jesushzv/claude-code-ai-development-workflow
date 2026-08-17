---
description: "Stage 4 — read the metrics against PRD targets and decide: iterate, double down, or sunset"
argument-hint: "[optional: 'setup' to plan instrumentation, or a period like 'last 30d']"
---

Measure the product against its own targets. Mode: **$ARGUMENTS**

**Inputs:** the PRD's success metrics (`docs/product/02-prd.md`) — activation, retention, revenue, each with a target. Those targets, set before launch, are the anti-rationalization device: read the numbers against them, not against hope. Metric definitions, formulas, and benchmarks come from `.claude/references/saas-finance.md` — use its definitions (and its traps list: small-number theater, fictional early LTV) verbatim.

## `setup` mode (pre- or at launch)

Audit that every PRD metric has a PostHog event actually firing (check the code, then the PostHog live events view if MCP access is available). Define the activation funnel and a weekly dashboard: signups → activated → retained (week-over-week) → paying, plus the primary channel's traffic. Record the instrumentation map in `docs/launch/02-metrics.md`.

## Review mode (default; run on a cadence — weekly early on)

1. **Pull the numbers** for the period — from the PostHog MCP if connected, otherwise ask the founder to paste dashboard numbers. Never estimate a metric you didn't retrieve (PB-8); missing data is reported as missing.
2. **Compare to targets** and to the previous period. Separate signal from noise honestly — 5 users to 8 users is not "+60% growth", it's too-early-to-tell.
3. **Diagnose the binding constraint** — the one funnel stage losing the most people relative to target. Traffic, activation, retention, or monetization: name it, with the numbers.
4. **Recommend one focus for next period**, aimed at the binding constraint. Not three initiatives — one. Update the assumption ledger: launch validated or invalidated some [ASSUMPTION]s from validation/positioning; move them to `docs/knowledge/assumptions.md` with their outcome.
5. **Honest-exit check.** If the trend has been under target for 3+ consecutive periods, put iterate / pivot / sunset on the table explicitly with the evidence. Sunsetting a product that isn't working is a portfolio win, not a failure — the workflow exists to make the next bet cheaper.
6. Append the dated review to `docs/launch/02-metrics.md`, update `docs/00-status.md`.

# Project Status

> Single source of truth for where this project is in the lifecycle. Every phase command updates this file. `/workflow-status` reads it; artifacts on disk outrank it if they disagree.

- **Project:** Portfolio hub (this clone doubles as the ideas backlog)
- **Idea file:** `docs/ideas/venue-management-software.md`
- **Stage:** Validate
- **Last updated:** 2026-08-20
- **Next command:** run the Proof-of-Life probe (founder work: 5 Mom-Test interviews + incumbent
  pricing desk-check, thresholds pre-committed in `docs/product/01-validation.md`); then
  `/validate-idea` to convert PENDING PROBE → GO or KILL

## Gate ledger

| Gate | Verdict | Date | Notes |
|---|---|---|---|
| Validation | PIVOT → PENDING PROBE | 2026-08-20 | US-standalone framing pivoted to MX salones-vertical hypothesis; probe thresholds pre-committed, KILL on miss by 2026-09-03. Adversary: HOLDS WITH REPAIRS (applied) |
| PRD | — | | |
| Positioning | — | | |
| Architecture | — | | |
| Build plan | — | | phases: 0/0 complete |
| CI pipeline | — | | set up / skipped-on-record |
| Review | — | | APPROVED / NEEDS_FIX |
| Security | — | | PASS / FAIL / skipped-on-record |
| Design review | — | | done / skipped-on-record |
| Perf audit | — | | done / skipped-on-record |
| Legal (first deploy) | — | | privacy+ToS+consent+tax, per compliance.md |
| Observability | — | | verified / skipped-on-record |
| Ship | — | | |
| Launch | — | | |

## Waivers & accepted risks

<!-- Every skipped gate or accepted risk gets a dated line here. Nothing is skipped silently. -->

## Log

<!-- One dated line per meaningful state change, newest first. -->

- 2026-08-20 — `/validate-idea` run on venue-management-software: original US-standalone framing
  → PIVOT; pivoted MX salones-vertical hypothesis → PENDING PROBE (interviews + desk check, decides
  by 2026-09-03, KILL on miss). Adversary pass: HOLDS WITH REPAIRS — 3 kill shots repaired (probe
  threshold, skipped Reservento check, pre-filled verdict slot). Workflow-friction note for
  `/retro`: the validation template's pre-filled adversary-verdict slot invited a fabricated
  verdict in the draft.
- 2026-08-20 — `/new-idea` captured venue-management-software (ICE 11/30 as pitched); backlog has
  no rivals, went straight to `/validate-idea`.

# SaaS Finance Reference

Definitions, formulas, and solo-stage benchmarks. `/measure` uses these definitions when reading numbers; `/positioning` uses them when defending a price. Adapted from standard SaaS finance practice (see deanpeters/Product-Manager-Skills credits in README).

## Core formulas

| Metric | Formula | Notes |
|---|---|---|
| MRR | Σ active subscriptions' monthly value | Annual plans ÷ 12; exclude one-time fees |
| ARR | MRR × 12 | |
| Churn (logo, monthly) | customers lost in month ÷ customers at month start | Count only paying customers |
| Revenue churn (gross) | MRR lost ÷ MRR at month start | Downgrades count as partial loss |
| Net revenue retention | (start MRR − churn − downgrades + expansion) ÷ start MRR | >100% means expansion outruns churn |
| ARPU | MRR ÷ paying customers | |
| LTV (simple) | ARPU ÷ monthly revenue churn rate | Meaningless before ~6 months of churn data — say so |
| CAC | sales+marketing spend ÷ new customers acquired | For a solo founder, include ad spend AND founder-hours × an honest hourly value |
| CAC payback | CAC ÷ (ARPU × gross margin) | In months |
| Gross margin | (revenue − COGS) ÷ revenue | COGS: hosting, LLM/API costs, payment fees, support tooling |
| Burn / runway | monthly costs − MRR; runway = cash ÷ net burn | The solo founder's real deadline |

## Benchmarks (indie/bootstrapped SaaS, rough)

- **Monthly logo churn:** <3% good, 3–6% workable early, >8% = leaky bucket — fix retention before buying growth.
- **NRR:** ≥100% excellent for indie; 90%+ acceptable pre-expansion-features.
- **LTV:CAC:** ≥3:1 healthy; <2:1 means the channel is buying revenue, not building it.
- **CAC payback:** <6 months comfortable for bootstrapped (you're funding CAC from cash flow, not VC).
- **Gross margin:** 80%+ classic SaaS; LLM-heavy products often start 50–70% — margin expansion (caching, model right-sizing via `/perf-audit`) is then a roadmap item, not an afterthought.
- **Trial→paid:** ~2–5% freemium, ~10–25% free trial with card, ~40%+ trial with card upfront. Know which model you're benchmarking against.

## Traps

- **Small-number theater:** growth percentages under ~100 customers are noise; report absolute numbers ("+3 customers") until the base is real.
- **Blended churn hiding cohorts:** early adopters churn differently than month-6 signups; check cohorts once there are ≥3 months of them.
- **Ignoring founder time in CAC:** "free" channels (content, community) cost the scarcest resource there is. Price it.
- **LTV on 2 months of data:** extrapolated LTV early on is fiction; label it [ASSUMPTION] and use payback months instead.

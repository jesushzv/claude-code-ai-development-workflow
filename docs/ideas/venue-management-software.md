# Idea: Venue Management Software

- **Status:** validating — see `docs/product/01-validation.md` v2, country-agnostic per founder direction (PENDING PROBE: desk check this week → priced arms by 2026-09-14 → deposits by 2026-09-28)
- **Captured:** 2026-08-20
- **One-liner:** An "operations-grade" venue/event management platform (bookings, BEOs, contracts, payments, notifications) exploiting durable UX/reliability/reporting gaps found in lowest-rated reviews of Momentus, Tripleseat, Perfect Venue, iVvy, Cvent, and Follett.

## Problem & person

An event/venue manager (banquet hall, restaurant private-dining, event center) runs their week
out of clunky incumbent software: BEO-to-run-sheet flows that take hours, notifications that miss
event changes, reporting that round-trips through Excel, and mobile apps without feature parity
[FACT — review-mining export, sampled lowest-rated reviews, 2026-08; six vendors cited].
Today they solve it by staying on the incumbent and padding with Excel/email — switching costs
(event history, deposits mid-flight) keep them there [INFERENCE].

Adjacent framing, MX: the owner of a salón de eventos / banquetera in Mexico runs cotización →
contrato → anticipo → evento → factura on Excel + WhatsApp + "el contador factura después"
[ASSUMPTION — no interviews yet].

## Why me, why now

- Business Helper (live product) already ships 5 of the 7 core venue workflow steps: quote builder
  with public signing link, OTP e-signature contracts, milestone payments via SPEI, CFDI 4.0
  invoicing, WhatsApp-first UX [FACT — own codebase]. Missing: event calendar, BEO/orden de servicio.
- Mexican SMB domain knowledge, Spanish-first GTM assets, Meta creative pipeline built 2026-08-18
  [FACT — own artifacts].
- No unfair advantage in the US market: no hospitality network, no case studies, English-market
  distribution from zero [FACT — honest "none"].
- Timing tailwind: none identified. Incumbent dissatisfaction is durable, not new [INFERENCE].

## Monetization guess

- As pitched (US standalone): venue pays ~$99–150 USD/mo — the price band Perfect Venue
  ($99/mo [FACT — perfectvenue.com/pricing, 2026-08-20]) and Tripleseat (~$100/mo+
  [FACT — Capterra, 2026-08-20]) already anchor.
- As MX vertical: salón pays $299–999 MXN/mo on existing Business Helper plans; venue-specific
  tier possible [ASSUMPTION — no willingness-to-pay evidence for MX venues].

## ICE score

Scored as pitched — a standalone operations-grade competitor for the US/global market:

| Impact | Confidence | Ease | Total |
|---|---|---|---|
| 6/10 | 3/10 | 2/10 | 11/30 |

Scoring notes (why each number, one line each):

- **Impact 6** — venue/ticketing software is a ~$2.3B slice of an $11–19B category [FACT — Mordor,
  MarketsandMarkets, Grand View, 2026]; real revenue ceiling, but founder enthusiasm is for the
  Mexican SMB mission, not US hospitality — dread risk on support-heavy weekend ops.
- **Confidence 3** — the *category* is proven (incumbents charge and retain), but the sampled
  pains are retention pains from lowest-rated reviews, not switching evidence; zero evidence anyone
  switches to a solo-founder entrant. Default-low per protocol.
- **Ease 2** — the export's own recommendation is six pillars (mobile parity, reliability,
  notification engine, reporting, low-code BEO tooling, workflow engines) plus continuously-tested
  integrations and human-support SLAs. Years for a team, not weeks for a solo founder.

Alternative framing (not a separate idea yet — a candidate pivot for `/validate-idea` to test):
**salones de eventos as a Business Helper vertical** re-scores roughly I6 / C3 / E7 ≈ 16/30 —
ease jumps because 5/7 workflow steps are already live; confidence stays low pending MX interviews.

## Riskiest assumption

**As pitched:** "Venue managers unhappy with incumbents will actually switch to a new entrant from
an unknown solo founder." If false — and switching-cost dynamics suggest it is [INFERENCE] — the
pain data is worthless as demand evidence.

**Cheapest Proof-of-Life probe:** 5 Mom-Test interviews with venue managers about *past behavior*:
"When did you last evaluate replacing your event software? What happened?" Pass = ≥2 of 5 spent
real time or money on a switch attempt in the last 18 months. (For the MX pivot framing, the
riskiest assumption shifts to "Mexican salones pay for software at all vs. free Excel+WhatsApp" —
probe: 5 interviews in MTY/GDL about how they collected anticipos last month.)

## Prior context

`docs/knowledge/` is empty (fresh portfolio) — nothing relevant found in this system. Outside it:
Business Helper (live, MX SMB cash-flow loop) is directly adjacent — its existence is the main
reason the MX-vertical framing exists. Pre-validation research memo (market sizing, competitor
pricing, MX incumbents EventControl/Salonify/Bisec) already drafted 2026-08-20:
https://claude.ai/code/artifact/b549c002-2ced-40d4-8d32-f6419d726d4f

# Idea: Purchase Order Tracking & Management System

- **Status:** raw
- **Captured:** 2026-08-21
- **One-liner:** PO tracking with cross-PO status visibility and bulk/automated updates, for teams stuck updating each purchase order one at a time in incumbent tools.

## Problem & person

[FACT — founder-supplied quote, provenance unverified] A user of "SupplyPro" complains: "You have to go into EACH PO to update information." The pitched pain is inadequate visibility across PO statuses plus labor-intensive one-at-a-time manual updates.

[ASSUMPTION] The person is a purchasing/procurement coordinator or ops manager at an SMB that issues enough POs (dozens–hundreds/month) for per-PO updating to hurt, but is too small for a real ERP. Today they use a lightweight PO tool (SupplyPro-class), spreadsheets, or an accounting package's PO module, and compensate with manual status-chasing over email.

Open interview questions (not asked — founder unavailable this session): which vertical/size of buyer, how many POs/month makes the pain real, and whether the quote came from systematic review mining or a single anecdote.

## Why me, why now

[ASSUMPTION] None stated. No known founder audience, domain experience in procurement, or distribution channel into purchasing teams. No obvious timing tailwind pitched. Honest "unknown, probably none" until the founder says otherwise — this caps Confidence.

## Monetization guess

[ASSUMPTION] Per-seat or per-company SaaS, ~$50–200/month per company, sold to the purchasing team lead. Category precedent exists — Precoro, Procurify, Order.co, Kissflow et al. charge in roughly this band — which cuts both ways: proof people pay for PO software, and proof the space is crowded.

## ICE score

| Impact | Confidence | Ease | Total |
|---|---|---|---|
| 5/10 | 3/10 | 4/10 | 12/30 |

Scoring notes (why each number, one line each):

- **Impact 5** — real B2B category with proven willingness to pay, but crowded (dedicated tools + ERP/accounting modules), and founder enthusiasm for procurement software is unstated — nothing suggests they'd love this market.
- **Confidence 3** — one user quote about one incumbent is a genuine pain signal but a single data point of unverified provenance; no evidence anyone would *switch* tools over it rather than wait for the incumbent to ship bulk-edit.
- **Ease 4** — basic PO CRUD + status board is weeks on the default stack, but a *sellable* v1 in this category almost certainly needs accounting/ERP integrations (QuickBooks at minimum) and must overcome data-migration switching costs — months, not weeks.

## Riskiest assumption

That the "update each PO individually" pain is severe enough to make a team **switch tools** — rather than being a feature gap the incumbent patches, or an annoyance users tolerate because switching (data migration, vendor re-onboarding, integration rewiring) costs more than the pain. A standalone tracker without integrations may never enter the workflow at all.

Cheapest Proof-of-Life probe: (1) desk check — mine G2/Capterra reviews of 3–5 incumbents (including the actual "SupplyPro" source) for recurrence of this exact complaint and check whether bulk-edit is already on incumbents' changelogs/roadmaps; (2) 5 Mom-Test interviews with people who administer POs weekly, focused on what they've already tried and what switching would cost them; (3) only if both pass, a priced landing page. Order matters — the desk check is nearly free and has a clean kill criterion (complaint is rare, or incumbents already shipped the fix).

## Prior context

Nothing relevant found — no purchase-order, procurement, or supply-chain ideas (live or killed) in `docs/ideas/` or `docs/knowledge/` as of 2026-08-21.

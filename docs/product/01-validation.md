# Validation Brief: Venue Management Software

- **Date:** 2026-08-20 — **Author:** `/validate-idea`
- **Verdict:** PIVOT (original framing) → PENDING PROBE (pivoted framing)

## Prior context

- `docs/knowledge/` and `docs/ideas/` were empty before this idea — fresh portfolio, nothing
  relevant found in-system.
- Outside the system: **Business Helper** (live product, businesshelper.app) already ships quote →
  OTP-signed contract → SPEI milestone payments → CFDI 4.0 invoicing for Mexican SMBs [FACT — own
  codebase, 2026-08-20]. This adjacency shapes the pivot below.
- Stage 0 capture: `docs/ideas/venue-management-software.md`, ICE 11/30 as pitched.
- Input data: a review-mining export sampling **lowest-rated** reviews of Momentus, Tripleseat,
  Perfect Venue, iVvy, Cvent, Follett (2026-08). Selection bias noted: retention pains of winning
  products, not switching evidence.

## Problem framing

**As pitched (US/global):** an event or venue manager at a banquet hall or restaurant
private-dining program runs bookings, BEOs, contracts and deposits through incumbent software that
is slow, glitchy, weak on mobile, and rigid on documents. When it fails, it fails in front of a
client — a BEO that takes hours to become a run sheet, a notification that never fired before an
event change. Today they stay on the incumbent and pad with Excel and email [FACT — review-mining
export + Capterra/G2/Trustpilot snippets, 2026-08-20].

**Pivoted (Mexico):** the owner of a salón de eventos or banquetera quotes bodas, XV años and
corporate events over WhatsApp, collects a ~50% anticipo to hold the date, and is legally required
to issue a formal receipt and a Profeco-registered adhesion contract (NOM-174-SCFI-2007) — but runs
all of it on Excel, WhatsApp and paper agendas [FACT — Profeco model contract at
rcal.profeco.gob.mx; heraldo.mx and vendor copy on the Excel/WhatsApp status quo; 2026-08-20].
When it fails: double-booked dates, anticipo disputes (468 Profeco complaints against salones in
H1-2021; 66 salones fined [FACT — eluniversal.com.mx, 2026-08-20]), and events delivered without a
factura.

## Demand evidence

**US/global (original framing):**

- Dissatisfaction is documented and durable: Tripleseat lock-in complaints ("apparent monthly plan
  is actually a full 12-month contract") [FACT — trustpilot.com/review/tripleseat.com, snippet
  2026-08-20]; Momentus "absolutely outdated… way too expensive" [FACT — G2, snippet 2026-08-20];
  Caterease "outdated looking and very slow" [FACT — Capterra, snippet 2026-08-20].
- Switching exists but is the **minority path**: ~75% of Perfect Venue's customers came off
  spreadsheets/Word; only ~25% off paid CRMs like Tripleseat ($4–6k/yr) [FACT — hngry.tv profile,
  snippet 2026-08-20]. Migration tooling ("Reunion" offers free Tripleseat migration) and
  "Tripleseat alternative" SEO pages exist [FACT — tryreunion.com, perfectvenue.com, 2026-08-20]
  → real switching search volume [INFERENCE — vendors don't fund migration teams for hypothetical
  demand].
- Ceiling evidence: Tripleseat claims 20,000+ venues [FACT — tripleseat.com, 2026-08-20]; Event
  Temple reached only ~$3.6M revenue with 33 people after ~a decade [FACT — GetLatka, 2026-08-20]
  → entrants can win, but it's a fragmented slow-grind category, not winner-take-all
  [INFERENCE].
- **Absence finding:** no organic "I'd pay for X" threads located; Reddit/Trustpilot direct fetch
  blocked by the research environment — practitioner chatter likely lives in private Facebook
  groups, unreached [FACT — search protocol log, 2026-08-20].

**Mexico (pivoted framing):**

- The anticipo/contract mechanic is real: 50% advance is the norm and Profeco requires formal
  receipts and registered contracts (NOM-174-SCFI-2007) [FACT — gob.mx/profeco, 2026-08-20].
  **Enforcement is weak, though** (adversary repair C2): the 468-complaints/66-fines figure is
  H1-2021 — a COVID mass-cancellation artifact — and ~66 fines against ~15–30k venues is a
  ~0.2–0.4% enforcement probability [FACT — eluniversal.com.mx; INFERENCE — arithmetic]. Compliance
  pressure alone is too weak to sell against; the pitch must be cash-flow value (cobrar anticipos
  faster, no double-bookings), with formalization as a bonus.
- A vendor category exists (≥5 products: EventControl, Salonify, Bisec, Reservento, Eventools)
  [FACT — 2026-08-20] but **no incumbent shows evidence of scale**: EventControl's iOS apps have
  too few ratings to display; Salonify lists ~46 CDMX / 19 MTY venues [FACT — app store +
  salonify.mx snippets, 2026-08-20] → tens-to-low-hundreds of paying venues each [INFERENCE].
- **The double-edged core finding:** thin incumbent traction means either the market won't pay
  (kill signal) or no one has executed well yet (opportunity). This brief cannot distinguish them
  from a desk — that is exactly what the probe below tests [INFERENCE].

## Competitor scan

| Alternative | Serves | Pricing [FACT] | The gap we exploit | Why they can't close it fast |
|---|---|---|---|---|
| Excel + WhatsApp + agenda | The actual MX incumbent | Free | No contracts, receipts, CFDI, date-conflict control | It's not a company |
| Do nothing / paper | Informal salones | Free | None — these are non-customers | — |
| Tripleseat | US restaurants/venues, 20k+ | ~$100+/mo, annual lock-in [Capterra/Trustpilot 2026-08-20] | MX: no SPEI, CFDI, Spanish, WhatsApp | MX fiscal rails are years of work with no US payoff |
| Perfect Venue | US indie venues | $99/mo [perfectvenue.com/pricing 2026-08-20] | Same MX gaps | Same |
| EventControl | MX salones | Tiers exist, MXN figures not indexed [eventcontrol.com.mx 2026-08-20 — **unverified**] | No payment rails/CFDI visible; solo-dev scale | Unknown — needs a direct pricing/product check |
| Salonify | MX salones | Subscription, amount unverified [2026-08-20] | Thin traction (~46 CDMX venues listed) | Unknown |
| **Reservento** | MX salones, WhatsApp-primary | **Free entry plan** + paid tiers [FACT — reservento.com.mx snippet via adversary pass, 2026-08-20; depth/traction unverified, direct fetch blocked] | It already ships availability calendar, WhatsApp quotes, and payment links (Stripe + Mercado Pago) — **it holds most of our wedge**; our remaining edge is OTP contracts + CFDI + SPEI | It may not need to — the probe must answer "why us over Reservento free" |

## Market size, honestly

Original framing (US standalone): not sized further — the verdict below pivots before TAM matters.
For the record: venue/ticketing software ≈ $2.3B slice of an $11–19B category [FACT — Mordor/
MarketsandMarkets/Grand View, 2026].

Pivoted framing (MX salones as a Business Helper vertical), arithmetic shown:

- SCIAN 531113 (alquiler de salones para fiestas): Jalisco alone = 2,251 establishments [FACT —
  IIEG/DENUE 2022, snippet 2026-08-20]. Jalisco ≈ 7% of national population → national ≈ 2,251 ÷
  0.07 ≈ 32,000, discounted for the class bundling teatros/estadios → **~15,000–30,000 salones**
  [INFERENCE — extrapolation, not a DENUE national read].
- SCIAN 722320 (banquetes): 1,300–2,500 nationally [FACT — conflicting pymes.org.mx /
  marketdatamexico.com snippets, 2026-08-20].
- SAM: launch metros (MTY, GDL, CDMX, TJ). GDL metro alone = 1,281 salones [FACT — IIEG]. Four
  metros ≈ 4,000–6,000 [ASSUMPTION — MTY/CDMX counts unverified, DENUE blocked].
- SOM at Business Helper pricing ($299–999 MXN/mo): capture 5% of SAM ≈ 250 venues × $599 MXN/mo
  ≈ **$150,000 MXN/mo ≈ $8–9k USD MRR** as the realistic ceiling of the vertical alone.

**Realistic ceiling sentence: ~250 customers × $599 MXN/mo.** Meaningful as a *vertical* of an
existing product sharing its infrastructure; too small to justify a standalone company build.

## Riskiest assumptions (ranked)

1. **MX salones will pay a monthly subscription at all.** Every incumbent's thin traction is
   consistent with "the market doesn't pay" — impact: kill × uncertainty: high. The probe targets
   this.
2. **Venues want formalization.** Profeco pressure lands on venues from the *consumer* side; the
   venue itself may prefer cash, no factura, no registered contract. Informality may be the status
   quo's feature, not its bug — impact: kill × uncertainty: high.
3. **Salones will pay when Reservento's entry tier is free.** The adversary's check shows
   Reservento already ships calendar + WhatsApp quotes + payment links with a free plan [FACT —
   snippet, 2026-08-20; depth unverified]. Our differentiation compresses to OTP contracts + CFDI
   + SPEI — impact: repositioning-or-KILL × uncertainty: high.
4. **Business Helper's loop fits without calendar+BEO being blockers.** Adversary repair C3: the
   calendar is not a light gap — double-booked dates are the top named failure, so for a salón,
   availability *is* the product. "5/7 built" counts steps, not weight — impact: scope ×
   uncertainty: medium-high; testable by demoing the live product unmodified.
5. **Salones are reachable via Meta ads at viable CAC** — impact: growth × uncertainty: medium;
   the existing creative pipeline makes this cheap to test later.

## Proof-of-Life probe

- **Probe:** 5 Mom-Test interviews with salón/banquetera owners in Monterrey or Guadalajara.
  Past-behavior script (never pitch, never hypotheticals):
  1. "Platícame del último evento que cerraste — ¿cómo le hiciste llegar la cotización?"
  2. "¿Cómo cobraste el anticipo? ¿Qué le entregaste como comprobante?"
  3. "¿Cuándo fue la última vez que un cliente te pidió factura? ¿Qué hiciste?"
  4. "¿Has perdido dinero o una fecha por un malentendido de apartado? ¿Qué pasó?"
  5. "¿Qué herramientas pagas hoy para administrar el salón? ¿Cuánto?"
  Plus, per adversary repair K1: "¿Pagas hoy por algún sistema o app para el salón? ¿Cuánto al
  mes?" — record the peso figure for every interviewee.
- **Pass threshold, set before running (adversary repairs K1 + C5 applied — the earlier draft's
  threshold was near-auto-pass and did not measure willingness to pay software):**
  **≥2 of 5 currently PAY for a software tool for the salón** (any tool, any amount — recorded in
  pesos), **or** have suffered a documented cash loss from a dispute/double-booking in the last
  12 months **and took a concrete paid or built step to fix it**. Running the salón, having staff,
  or issuing paper recibos does NOT count — that is the status quo working. Compliments and "sí lo
  usaría" count as nothing. If the result lands exactly on the 2-of-5 boundary, extend to 8
  interviews before calling it (binomial noise at n=5 is ~26% false-pass at a 20% base rate).
- **Pre-committed FAIL branch (adversary repair C1):** threshold missed by 2026-09-03 → **KILL**,
  lesson recorded in `docs/knowledge/lessons.md`. No extension, no re-litigation without new
  evidence.
- **Secondary desk-check (this week, no founder time):** open EventControl, Salonify, and
  Reservento pricing pages in a real browser; record MXN prices and product depth. The adversary's
  snippet-level check already confirms Reservento ships calendar + WhatsApp quotes + payment links
  with a free plan — if the direct check confirms real traction and depth, assumption #3 fails and
  the pivot is repositioned (OTP-contract + CFDI + SPEI wedge) or killed.
- **Founder-capacity cap (adversary repair C4):** Business Helper is mid-launch and this probe
  must not displace launch work — total budget: the interviews (~5 hrs) + the desk check (~1 hr).
  **No code is written for this vertical before the probe passes.** If it passes, the first "build"
  is a marketing segment page demoing the live product unmodified, not a calendar.
- **Result:** pending — interviews are founder work; expected within 2 weeks (by 2026-09-03).

## Adversary verdict

**HOLDS WITH REPAIRS** (adversary pass run 2026-08-20; all repairs applied in this revision).

Kill shots and how they were resolved:

- **K1 — probe threshold was near-auto-pass and didn't measure software willingness-to-pay.**
  Repaired: threshold now requires current paid-tool spend (in pesos) or documented loss + concrete
  fix attempt; status-quo behaviors explicitly excluded; boundary results extend to n=8.
- **K2 — the self-declared cheapest kill test (Reservento check) was skipped.** The adversary ran
  it: Reservento is WhatsApp-primary with calendar, quotes, payment links, and a **free entry
  plan** [FACT — snippet, 2026-08-20]. Incorporated into the competitor scan and assumption #3;
  a real-browser depth check remains in the probe.
- **K3 — the draft's adversary section claimed a verdict before the pass ran** — a fabricated
  success state. Repaired by this section; noted as a process lesson for `/retro`: templates with
  pre-filled verdict slots invite exactly this.

Cracks repaired: C1 pre-committed KILL branch added; C2 Profeco figure reframed as a COVID
artifact and the compliance wedge demoted to a bonus; C3 "5/7 built" re-weighted — the calendar is
the heavy missing piece; C4 founder-capacity cap added (no build before probe passes); C5 n=5
statistical weakness mitigated via the paid-tool criterion + boundary extension to n=8.

What survived the attack: the TAM arithmetic and its "too small standalone" conclusion, the fact
labeling (spot-checked), the US PIVOT verdict (three independent legs), and informality-as-rational
ranked kill-level (assumption #2).

## Verdict & reasoning

**Original framing (standalone operations-grade competitor, US/global): PIVOT.**
The demand evidence cuts against it three ways: (1) the winning wedge in this category is
converting spreadsheet users, not poaching incumbents — and Perfect Venue already owns that wedge
at $99/mo with a 4.8 G2 rating [FACT]; (2) the scale precedent is a decade to ~$3.6M ARR with 33
people [FACT — Event Temple]; (3) the export's own recommended differentiators (reliability SLAs,
continuously-tested integrations, human support) are the commitments a solo founder is worst
positioned to make [INFERENCE]. Per the pivot procedure — **what survives:** the problem mechanism
(quote → contract → deposit → event → invoice) and the non-consumption wedge. **What changes:** the
audience (US venue managers → MX salones/banqueteras) and the vehicle (standalone product →
Business Helper vertical).

**Pivoted framing (salones de eventos vertical for Business Helper): PENDING PROBE.**
The mechanism is legally load-bearing in Mexico (NOM-174 receipts/contracts, documented disputes),
the infrastructure is ~5/7 built, and no local incumbent shows scale — but that same thin traction
is the strongest argument the market may not pay. The interview probe above decides;
**PENDING PROBE → GO** when the pass threshold is met by 2026-09-03.

**Top 3 assumptions that would flip the verdict:** (1) salones don't pay for software — flips to
KILL; (2) venues prefer informality over formalization — flips to KILL; (3) Reservento already
executes the wedge at scale — flips to reposition-or-KILL.

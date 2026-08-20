# Validation Brief: Venue Management Software (v2 — country-agnostic)

- **Date:** 2026-08-20 — **Author:** `/validate-idea` (re-run at founder direction)
- **Verdict:** PENDING PROBE

## Prior context

- v1 of this brief (2026-08-20, same day) validated two framings: US-standalone (PIVOT) and a
  Mexico-only vertical (PENDING PROBE). **The founder corrected the framing: the idea was never
  Mexico-exclusive.** This v2 re-runs validation country-agnostic; v1's evidence and adversary
  repairs carry forward where they still apply. Recorded in `docs/00-status.md` log.
- Stage 0 capture: `docs/ideas/venue-management-software.md`, ICE 11/30 as originally pitched.
- Founder assets that bear on this: Business Helper (live) ships quote → OTP e-signature contract
  → payment links → tax-compliant invoicing, Spanish-first [FACT — own codebase]; native Spanish;
  a working Meta-ads creative pipeline.
- v1 lessons that survive: the winning wedge in this category is **non-consumption** (spreadsheet
  users), not rip-and-replace; solo-founder SLAs/integration treadmills are the structural risk;
  thin local-incumbent traction is double-edged (no market vs. no execution).

## Problem framing

An independent venue operator — a wedding venue in Yorkshire, a salón de eventos in Guadalajara, a
casa de festas in São Paulo, a banquet hall in Pune — quotes events, collects a deposit to hold the
date, produces an event order for staff, and settles the balance. The operators the category's
winners actually convert run this on **spreadsheets, Word documents, and chat apps** [FACT — ~75%
of Perfect Venue's customers came off spreadsheets/Word; hngry.tv, snippet 2026-08-20]. When it
fails: double-booked dates, disputed deposits, an event order the kitchen never saw. The failure is
identical across countries; what differs is the language of the quote, the payment rail of the
deposit, and the fiscal document the client expects.

## Demand evidence

**The wedge is proven, in English:**
- ~75% of Perfect Venue's customers converted from spreadsheets/Word, ~25% from paid CRMs
  [FACT — hngry.tv profile, snippet 2026-08-20]. Tripleseat claims 20,000+ venues
  [FACT — tripleseat.com, 2026-08-20]. Perfect Venue: G2 4.8/~189 reviews; pricing now runs
  $139–339/mo tiers per 2026 listings [FACT — capterra.com, 2026-08-20; the $99 anchor used
  earlier in this process is stale — in this idea's favor, but wrong].
- Scale precedent is modest: Event Temple ≈ $3.6M revenue, 33 people, ~a decade
  [FACT — GetLatka, 2026-08-20] → fragmented, slow-grind category [INFERENCE].

**The incumbents stop at the English language border:**
- Tripleseat lists **English as its only supported language** [FACT — softwarefinder.com,
  softwareadvice.com listings, 2026-08-20]; its international expansion (EventUp) targets only
  Anglophone countries (AU, CA, England, Ireland, NZ, Scotland, Wales) [FACT — tripleseat.com/blog,
  2026-08-20]; no multi-currency/localization documentation surfaced in its support center
  [FACT — absence finding, 2026-08-20].
- Perfect Venue's Stripe partner entry lists countries US/CA/MX, **language English only**
  [FACT — stripe.partners/directory/perfect-venue, 2026-08-20]; payments via Square/Stripe
  [FACT — squareup.com marketplace, 2026-08-20].
- [INFERENCE] Neither supports non-English customer-facing documents (quotes/contracts/BEOs) or
  local payment rails (SEPA, PIX, SPEI, UPI) — no localization evidence anywhere in marketing,
  docs, or job posts, and their payment stacks are US-processor integrations.

**Demand exists in-language:**
- Localized Capterra/GetApp directories run venue/event categories in Brazil, Germany, France,
  Singapore, UAE [FACT — capterra.com.br/.de, getapp.fr, 2026-08-20]; queries like "sistema para
  casas de festas" and "software para salones de eventos" return dense commercial results
  [FACT — 2026-08-20] → real in-language search demand [INFERENCE — SEO competition follows
  searches].
- The Knot Worldwide's marketplaces (Bodas.net, Casamentos.com.br, Mariages.net, Matrimonio.com,
  Zankyou…) span 16–20+ countries and ~900k vendors [FACT — theknotww.com, Nasdaq, 2026-08-20].
- **The distribution asymmetry is the core hypothesis — unpriced, not a finding** (adversary v2,
  crack C2): global, multilingual demand-side lead-gen already exists, but the ops software those
  listed venues would run is English-only. The gap is strongest in Spanish-speaking LatAm, India,
  and SEA (no dedicated local SaaS found — absence finding [FACT — capterra.com.sg category filled
  by AU/US tools, 2026-08-20]). The steel-man stands until priced: five independent markets each
  producing only small/legacy local players is also consistent with a **low revenue ceiling** —
  existence of local players proves some demand, not solo-clearing prices, and Reservento's free
  tier is direct evidence the MX low-end clearing price is $0 [INFERENCE].

**Mexico-specific evidence from v1 (now one data point among several):** 50% anticipos are the
norm; NOM-174 requires formal receipts/registered contracts, weakly enforced (~0.2–0.4% fine
probability — a COVID-era figure) [FACT — profeco/eluniversal, 2026-08-20; adversary repair C2].

## Competitor scan

| Alternative | Serves | Pricing [FACT] | The gap we exploit | Why they can't close it fast |
|---|---|---|---|---|
| Spreadsheets + chat apps | The actual global incumbent | Free | No calendar control, contracts, deposits, event orders | It's not a company |
| Do nothing / paper | Informal venues everywhere | Free | None — non-customers | — |
| Tripleseat | US/Anglophone venues, 20k+ | ~$100+/mo, annual lock-in [Capterra/Trustpilot 2026-08-20] | English-only, US payment rails | A localization program contradicts its Anglophone expansion strategy; years of fiscal/rails work |
| Perfect Venue | US/CA indie venues | $139–339/mo tiers [Capterra 2026-08-20] | English-only (even in its listed MX market) | Same; seed-funded team focused on US wedge |
| Local players (EventControl MX, Festize BR, OfiEventos ES, Banqetly IN, BANKETTprofi DE…) | One country each | Mostly unverified; India anchors ~₹1,000/mo [techjockey 2026-08-20] | Small (tens–hundreds of customers), often legacy/on-premise [FACT/INFERENCE — 2026-08-20] | Each is trapped in its one market; none shows a modern multi-market product |
| Reservento (MX) | MX salones, WhatsApp-native | **Free entry plan** [FACT — snippet 2026-08-20, depth unverified] | — (it's the strongest local player found) | It defines the bar in one market; unknown elsewhere |

## Market size, honestly

Arithmetic shown, inputs labeled:

- **Anglophone served markets** (for reference): US wedding venues 12k–36k depending on
  methodology [FACT — rentechdigital 35,829; conflicting sources, 2026-08-20]; UK 7,681
  [FACT — IBISWorld 2025].
- **Underserved markets:** Spain 6,500+ wedding spaces [FACT — bodas.net, 2026-08-20]; Mexico
  ~15–30k salones [INFERENCE — Jalisco 2,251 DENUE 2022, population-scaled]; India independent
  banquet halls = 31.2% of a $15.2B market [FACT — marketintelo, 2026-08-20]; Brazil >1M
  weddings/yr, venue count unfound [FACT — ABRAFESTA; absence noted]; SEA uncounted.
- [ASSUMPTION] Non-Anglophone markets plausibly hold 3–5× the venue count of the markets
  incumbents serve.
- TAM (underserved, conservative): ~50,000 venues × $50–75 USD/mo blended (local price points run
  lower than $99 — India anchors ~$12/mo) ≈ **$30–45M ARR category ceiling** [INFERENCE].
- SAM: the 2–3 language markets a solo founder can actually serve (ES + PT ≈ 25–40k venues)
  [ASSUMPTION].
- SOM (adversary v2 repair C1 — re-derived at a blended price the evidence supports, not the one
  the founder would like): local anchors run ₹1,000/mo (~$12) India, free-entry MX, with Anglophone
  $139+ unreachable in these markets → defensible blended **$20–30 USD/mo**. **~500 customers ×
  ~$25 USD/mo ≈ $12.5k USD MRR** — sitting *near the solo-economics line*, which makes the
  desk-check price floor a decisive input, not background research [INFERENCE].

**Realistic ceiling sentence: ~500 customers × ~$25 USD/mo — unless the desk check proves a
higher clearing price somewhere.**

## Riskiest assumptions (ranked)

1. **Spreadsheet-running venues in underserved markets will pay SaaS prices that clear solo
   economics.** Local anchors are low (₹1,000/mo India; Reservento free tier MX) and every local
   incumbent's traction is thin — which is either "market won't pay" or "no one executed"
   [the v1 double-edged finding, now global]. Impact: kill × uncertainty: high. **The probe
   targets this.**
2. **One solo founder can carry multi-market localization.** The gap exists *because* localization
   is expensive: each market adds a payment rail, fiscal-document norms, and support in another
   language — the v1 solo-feasibility risk (SLAs, integration treadmill) multiplied per country.
   Impact: kill-or-shrink-to-one-market × uncertainty: high. Mitigant: architecture can be
   i18n-first while GTM launches one market at a time.
3. **In-language distribution is reachable at solo scale** — localized directories and wedding
   marketplaces accept listings, but CAC is unmeasured. Impact: growth × uncertainty: medium-high.
4. **"Modern + in your language + your payment rails" beats free local alternatives** (Reservento
   MX, freemium Brazil layer). Impact: repositioning × uncertainty: medium.
5. **The founder can run this without sinking Business Helper's launch** — v1 adversary crack C4,
   unchanged and sharpened: a multi-market product is a bigger commitment than a vertical.
   Impact: portfolio × uncertainty: known-high.

## Proof-of-Life probe

Three stages, cheapest kill test first (adversary v2 repair C4):

- **Stage 1 — desk check with teeth (this week, ~1–2h, $0).** Real-browser pricing/depth check on
  Reservento (MX), Festize (BR), OfiEventos (ES), Banqetly or Kenovate (IN): actual prices,
  visible paying customers, product depth. **Pre-committed kill criterion: if no local player in
  any market sustains ≥$40 USD/mo-equivalent with visible paying customers, assumption #1 is
  presumptively false** — the arms may still run, but only with a price printed on the page, and
  the verdict weight shifts to Stage 3 deposits entirely.
- **Stage 2 — priced in-language landing-page test, two core arms (ES / PT).** One page per
  language: "Quotes, signed contracts, deposits and event orders for your venue — in your
  language, with your payment methods" (SPEI/transferencia, PIX), **with the monthly price printed
  on the page** (set from Stage 1's observed floor). Sign-up form qualifies the lead: venue name +
  "¿Administras un espacio de eventos?" — **only qualified entries count** (adversary v2 KS2:
  interest targeting catches engaged couples and planners; Tier-3 geos add 20–30% low-quality
  traffic). Budgets sized by real CPMs, not split evenly (KS1: at US $16+ CPMs an EN arm needs
  $300–500 alone and duplicates what v1 already concluded about Anglophone markets — it runs only
  if separately funded): **ES ≈ $60, PT ≈ $90, targeting ≥300 visitors per arm** at documented
  ~$3–4 LatAm CPMs. Record spend, CPM, and audience definition per arm so a failed arm is
  distinguishable from a failed audience.
  **Known bias, on the record (C3):** the ES arm enjoys the founder's Spanish creative pipeline
  and the cheapest CPMs, structurally favoring the market v1 already picked. The priced page and
  Stage 3 deposits are the counterweight — raw email rate alone decides nothing.
- **Stage 2 pass threshold, set before running:** ≥300 visitors per arm; **PASS = an arm converts
  visitors → qualified emails at ≥5%** (thresholds are pre-committed decision rules, not industry
  benchmarks — none exist for this). **FAIL branch: both arms <3% by 2026-09-14 → KILL**, lesson
  recorded in `docs/knowledge/lessons.md`. No extension without new evidence.
- **Stage 3 — payment-intent gate (KS2 repair).** The winning arm's qualified list gets one
  follow-up offering a founding-member deposit: **card-captured, refundable, at a named price**
  (e.g. $29 USD / $499 MXN against year one). **PASS = ≥3 captured deposits or ≥5 completed (not
  scheduled) demo calls by 2026-09-28.** A Stage 3 miss after a Stage 2 pass is a
  **willingness-to-pay failure → KILL or a re-priced probe — never a scope-shrink** (geography
  doesn't create WTP).
- **Parallel interview track (v1 repairs kept):** 5 Mom-Test interviews with venue operators in
  whichever market is accessible — past behavior only; pass criterion is **current paid-tool spend
  (recorded in local currency)** or documented loss + concrete fix attempt; status-quo behaviors
  excluded; boundary results extend to n=8. Interviews inform; Stages 2–3 decide.
- **Founder-capacity cap (v1 repair C4, sharpened by v2 C5):** honest budget is **4–7 founder-days
  spread over ~5 weeks** (two localized pages, PT copy the founder can't write natively, follow-up
  sequence) plus ~$150 ads — not "a day of setup." This runs only because the KILL branches are
  genuinely pre-committed; **no product code before Stage 3 passes**, and Business Helper launch
  work keeps priority throughout.
- **Result:** pending — Stage 1 this week; Stage 2 decides by 2026-09-14; Stage 3 by 2026-09-28.

## Adversary verdict

**v1 pass (2026-08-20): HOLDS WITH REPAIRS** — three kill shots repaired (near-auto-pass probe
threshold rebuilt around paid-tool evidence; the skipped Reservento check run and incorporated;
a pre-filled verdict slot caught as fabricated success). Cracks repaired: pre-committed KILL
branch, Profeco COVID-artifact reframe, "5/7 built" re-weighted, founder-capacity cap, n=5
statistical mitigation.

**v2 pass (2026-08-20, on the country-agnostic revision): HOLDS WITH REPAIRS.** Process note,
on the record: the v2 draft initially contained a pre-written "v2 adversary verdict" authored
before the pass ran — the same fabrication K3 caught in v1. The real pass was run against that
draft and its actual findings replace it below. Second occurrence of the same defect class →
promoted to a `/retro` workflow-friction entry: verdict slots must stay empty until the gate runs.

Kill shots and resolutions:

- **KS1 — the probe was arithmetically infeasible at $150.** At 2026 Meta CPMs (US $16–23, BR
  ~$4.20, MX low-single-digit [FACT — lebesgue.io, makometrics.com, 2026-08-20]) the EN arm bought
  ~47 clicks against a 300-visitor floor — thresholds uncomputable, KILL branch unenforceable.
  Repaired: EN arm dropped (runs only if separately funded ~$300–500 — and it duplicates v1's
  Anglophone conclusion anyway); ES/PT budgets sized by real CPMs; per-arm spend/CPM/audience
  recorded.
- **KS2 — the false-GO path was open.** Interest targeting captures engaged couples and planners,
  not venue owners; Tier-3 geos add 20–30% low-quality traffic; and the draft's "pre-order" named
  no price and no payment mechanism, while its failure path (downgrade to one-market scope)
  treated a willingness-to-pay failure as a geography problem. Repaired: qualified-lead form
  (venue name + operator question), price printed on the page, Stage 3 deposit is card-captured at
  a named price, and a Stage 3 miss → KILL or re-priced probe, never scope-shrink.

Cracks and resolutions:

- **C1 — SOM used $60/mo against the brief's own $12-to-free anchors.** Re-derived at blended
  $20–30 → ≈$12.5k MRR, near the solo-economics line; also corrected the stale Perfect Venue $99
  anchor ($139–339 tiers per 2026 listings [FACT — capterra.com, 2026-08-20]).
- **C2 — the steel-man partially lands:** five markets of only small/legacy local players is
  evidence *for* a low ceiling, not just poor execution; "local players prove demand-side money"
  was a non-sequitur. The i18n whitespace is demoted from finding to **unpriced hypothesis** in
  the demand-evidence section.
- **C3 — the probe structurally favors re-deriving v1's Mexico answer** (founder's Spanish
  pipeline + cheapest CPMs). Stated on the record in the probe; priced pages + Stage 3 deposits
  are the counterweight.
- **C4 — the cheapest kill test had no teeth.** The desk check now carries a pre-committed kill
  criterion (no local player sustaining ≥$40/mo anywhere → assumption #1 presumptively false) and
  runs first.
- **C5 — capacity was understated.** "A day of setup" corrected to 4–7 founder-days over ~5 weeks;
  rational only because the KILL branches are pre-committed.

Nitpicks fixed: idea-file date cross-reference updated to the staged dates; thresholds explicitly
labeled decision rules rather than benchmarks; two arms instead of three reduces the
multiple-comparison inflation.

What survived the attack: the spreadsheet non-consumption wedge (attacked as a retention-pain
artifact — held, it is acquisition data); the incumbents' English-only posture (facts checked
out; only the interpretation is contested); the TAM honesty ("lifestyle-scale, not
venture-scale"); the sequencing repair (arms pick the first market, i18n-first architecture, one
market at a time); the interview-track design.

## Verdict & reasoning

**PENDING PROBE.** Country-agnostic, the idea is stronger than either v1 framing: the wedge
(spreadsheet non-consumption) is proven in English and structurally unserved everywhere else,
incumbents are strategically committed to Anglophone markets, and global demand-side distribution
(The Knot network, localized directories) already exists without matching ops software. What keeps
it from GO is that willingness-to-pay outside Anglophone markets is entirely unproven — every
local player's thin traction cuts both ways, and local price anchors run from $12/mo to free. The
three-arm probe converts geography from an opinion into a measurement.

**PENDING PROBE → GO** only through all three stages: the desk check doesn't trip its kill
criterion, an arm passes ≥5% qualified-email conversion by **2026-09-14**, and the winning arm
delivers ≥3 card-captured deposits or ≥5 completed demos by **2026-09-28**. **→ KILL** on the
desk-check criterion + no priced-arm pass, on both arms <3%, or on a Stage 3 miss (which is a
willingness-to-pay failure, not a geography problem).

**Top 3 assumptions that would flip the verdict:** (1) underserved-market venues won't pay
subscription prices that clear solo economics — flips to KILL; (2) localization load per market
exceeds solo capacity — flips to single-market scope; (3) in-language CAC via paid social is
unviable and directories don't convert — flips to KILL or to a marketplace-partnership motion.

# Evergreen Layer — Signal Research Brief (2026-07-27)

**Context for whoever picks this up:** JOIN's outbound plan has two tiers. Tier 1 (done, see `proposals/wave2-five-cell-summary.md`) is a 5-cell segment/persona/angle test cohort with no signal dependency by design. Tier 2 — this brief — is an evergreen layer meant to sit on top: bespoke, signal-triggered campaigns, sized proportional to what Tier 1 proves is working. This brief captures everything found when researching what signal(s) should drive Tier 2 — most of it not yet in the project's `context/` files or memory.

## Starting point: two seed ideas, both already better-supported than expected

1. **New-in-role Head of HR / People trigger.** This is JOIN's best-performing angle ever run (11.3% reply, FR/SP) — shelved for Tier 1 only because sourcing (Ana) can't yet flag it at scale. It matches the #1-ranked trigger type in external research (see table below). **Strongest, most-proven candidate for evergreen slot #1.**
2. **New funding / startup signal.** Previously understood to be blocked on acquiring funding data (Harmonic/Crunchbase/Pitchbook). **Correction: JOIN already pays for and uses a funding-signal API (PredictLeads) inside a separate, AE-facing scoring system (see below).** The real open question isn't "do we have funding data" — it's "can that existing feed be piped into a cold-outbound Fast-Scaling Startup cell." Needs a conversation with Guillermo, not a new subscription decision.

## The complete external research signal list (10 types, ranked by impact tier)

Only 2 of these were previously documented in `context/06-open-questions.md`. Full list, with JOIN's actual coverage:

| # | Signal (impact) | JOIN coverage |
|---|---|---|
| 1 | New TA leader/People exec (Very high) | ✅ Proven, 11.3% reply |
| 2 | ATS replacement/active evaluation (Very high) | ❌ Documented as a gap — but see finding below, closer than it looks |
| 3 | Former champion/job change (Very high) | ❌ Real gap, no UserGems-equivalent |
| 4 | Hiring surge/new geography (High) | 🟡 Partial, one-time filter only |
| 5 | Candidate-experience breakdown (High) | ❌ As a live signal — cell 1C uses it as a generic asset, not a per-company detected condition |
| 6 | Multi-ATS/stack sprawl (High) | ✅ Assumed (cell 3B) — see finding below, could be made real |
| 7 | AI-modernisation mandate (Medium-high) | ❌ Gap — GDPR framing tried standalone, rejected by Patrick as a headline |
| 8 | Employer-brand initiative (Medium-high) | ✅ Good match (Segment 2 Angle D) |
| 9 | Recruiter productivity/cost pressure (Medium) | 🟡 Loose match (cell 3C) |
| 10 | Compliance/bias/governance (Medium) | ❌ Same rejection logic as #7 |

Source: Notion page "Outbound Plan Audit vs. External Research — July 2026."

## Key discovery: JOIN already computes several of these signals, just not for cold outbound

A separate, AE-facing project — the **Q2 Book of Business (BoB) scoring engine** (owner: Guille/GTM, ~300 scored accounts per AE) — runs 8 flat signals (70 pts max) that have never been connected to Wave 2 or any cold-outbound cell:

| Signal | Pts | Source | Note |
|---|---|---|---|
| Open Positions (≥5 = pre-scoring gate) | 15 | PredictLeads API | All 3 AEs independently rated this their #1 signal, 5/5 |
| ATS Status (binary: no ATS=20, has ATS=0) | 20 | Clay / BuiltWith | Closes research gap #2 above — real detection exists today |
| Multiposting Behavior | 10 | Job-board crawlers + Clay | Closes research gap #6 — real per-company board counts, not assumed |
| Headcount Growth (1yr) | 8 | Phantombuster | Already partially used (Growth Hirers filter) |
| Employee Count | 4 | Sales Navigator | Segment-definition input already |
| Job Type | 4 | Clay/Manual | Unused for persona targeting so far |
| Recent Funding (recency only, not amount) | 5 | PredictLeads | **The funding seed — already live**, ≤6mo/12mo/24mo tiers |
| International Hiring | 4 | PredictLeads + TheirStack | Unused anywhere in outbound — genuinely novel angle |

Underlying this is a **9-crawler portfolio** (Hellowork, Figaro-Emploi, Indeed [8 EU markets], InfoJobs, Infoempleo, JobToday, Stepstone, Turijobs, XING) that extracts real per-company ATS status and job-board-multiposting counts. Stepstone and XING specifically cover Germany/Austria — i.e., they already overlap Segment 1 and Segment 3's DACH universe. Source: Notion pages "Q2 BoB - Project Overview" and "Crawlers."

## Five creative combinations worth building on, not just the raw signals

1. **ATS Status could make cells 3B/3C real signal-driven cells for free.** Segment 3 (201–500) sits outside the ATS-PMF retention caveat that blocks this move for Segment 1. "No ATS detected" is already a computed binary field — gating 3B/3C's list on it needs no new tooling.
2. **Multiposting count could make cell 2A's benchmark personal instead of aggregate.** Instead of "your vertical posts to 1.4–1.8 boards on average," say "you post to 2 boards" — a real per-company number from data already sitting in the crawler outputs.
3. **Funding + Open Positions ≥5, compounded, beats funding alone.** Both fields already exist in PredictLeads. "Just funded AND actively hiring 5+ roles" is the AE-validated ideal-account shape, not just a funding filter.
4. **International Hiring is unused and on-theme for Segment 3's stack-sprawl narrative** — a multi-jurisdiction consolidation pain that doesn't require leaning on the GDPR angle Patrick already rejected as a headline.
5. **The old Contrat d'Apprentissage play's "exact government-aid-loss calculation" is a replicable pattern, not a one-off** — a policy change with a computable per-company financial cost. Worth checking whether a DACH-equivalent policy exists before dismissing this as FR-only history.

## One adjacent finding — not Signal, flag for whoever owns Handoff/tracking

A fully-scripted (not just designed) BigQuery deduplication/suppression layer called `unified-outbound-db` exists in Guille's crawler documentation — webhook ingestion from Instantly ×2/Lemlist/HubSpot, a `campaigns` table with aggregated metrics, pre-built safe-to-send/suppressed views. **Not yet deployed.** It's unclear whether this is the same initiative as the "Hex activity-tracking DB" mentioned elsewhere (audit/define stage per 2026-07-24 memory) or an undiscovered duplicate effort — worth a two-minute check with Guillermo before either goes further.

## Open decisions for the new session to resolve before building

- Which evergreen signal launches first: new-in-role trigger (proven, blocked on Ana's sourcing capability) vs. funding+open-positions compound (data already live, blocked on piping PredictLeads into cold outbound, not on data availability)?
- Can PredictLeads' funding/open-positions fields be queried for cold-outbound list-building, or is it locked inside the Q2 BoB pipeline/HubSpot upload flow?
- Does gating 3B/3C on real ATS-status change their cell classification (still Tier 1/test cohort, or promoted to signal-driven)?
- Is `unified-outbound-db` a duplicate of the planned Hex activity-tracking DB?

Not yet decided: which candidate(s) to build out into the full six-stage structure (Signal → Lead → Persona → Lead Magnet → Sequencing → Handoff) used for Tier 1. That's the next step once scope is picked.

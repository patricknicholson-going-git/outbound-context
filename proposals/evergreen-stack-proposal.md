# Evergreen Layer — Proposal (2026-07-27)

## Executive summary

Outbound currently runs on Wave 1 (warm, launching now) and Wave 2 (a disciplined 5-cell cold test cohort, DACH-only, segment/persona/angle test with no signal dependency by design — see `wave2-five-cell-summary.md`). This proposal is the layer meant to sit on top of that: **six always-on, signal-triggered campaigns**, sized proportional to what Wave 2 proves is working, that don't need a fresh list pulled each time because the underlying trigger keeps regenerating on its own.

Three of the six can start now — the data already exists inside tools JOIN already pays for, and the only blocker is sourcing/piping work, not proving the idea. The other three need a moderate build or a legal answer first, laid out below so nothing is presented as more ready than it is.

**The ask coming out of this meeting:** sign-off to prioritize the sourcing/piping work for Evergreens 1–3, plus three specific conversations (Ana, Guillermo, Legal) detailed at the end.

## Why "evergreen" and why now

Every signal below is chosen because the pool of qualifying companies never runs dry — funding rounds, new HR hires, and job postings going stale all happen continuously across the market, so once built, each of these runs indefinitely without a fresh list-building effort. That's what separates this layer from Wave 2: Wave 2 is a one-time test cohort; this is meant to be permanent infrastructure.

## The six signals

### Evergreen 1 — Fast-growing start-ups (Series A/Seed funding)

- **Signal:** company recently raised Seed or Series A funding.
- **Why it matters:** money + growth intent — likely formalizing hiring for the first time. Dual-product fit: works for both ATS and TA/multiposting.
- **Backing:** data's already live (PredictLeads, inside the internal Q2 BoB scoring tool) — no new data source needed.
- **Lead magnet:** a quick "scaling readiness" check — is hiring capacity keeping pace with what the raise implied.
- **Status: ready now**, pending piping work.

### Evergreen 2 — Open positions ≥ 5

- **Signal:** company currently has 5 or more roles open.
- **Why it matters:** hypergrowth, or the current hiring approach isn't keeping up.
- **Backing:** AE-validated — all 3 AEs independently rated this their #1 signal. Data's already live.
- **Lead magnet:** a personalized board-coverage snapshot — how many boards they post to vs. peers their size.
- **Status: ready now**, pending piping work.

### Evergreen 3 — New Head of HR / People

- **Signal:** a new HR/People leader was just appointed.
- **Why it matters:** inherits someone else's stack, still actively deciding what to keep or replace in their first weeks.
- **Backing:** JOIN's best-performing angle ever run — 11.3% reply (FR/SP). Blocked on sourcing at scale, not on strategy.
- **Lead magnet:** a "First 90 Days" hiring-stack audit checklist.
- **Status: ready now**, pending sourcing capability.

### Evergreen 4 — Job reposted / relisted

- **Signal:** the same role gets posted again within weeks.
- **Why it matters:** not an inference — the first attempt to fill it already failed, so the need is live and current, not guessed.
- **Backing:** requires diffing crawler snapshots over time (moderate build, no new data source).
- **Lead magnet:** direct — "your reposted [Role] role — here's likely why the first round came up short."
- **Status: needs a build.**

### Evergreen 5 — International expansion into a market JOIN operates in

- **Signal:** a company's first job post in a country where JOIN has deep local job-board coverage — Germany/Austria (Stepstone, XING), France (Figaro-Emploi, Hellowork), Spain (InfoJobs, Infoempleo). Not "any cross-border hire, anywhere" — specifically a first hire into DACH/FR/ES.
- **Why it matters:** two things at once — it's a growth indicator (a company expanding is a company spending), and it's a genuine capability gap: they don't yet know this market's job-board landscape, compliance quirks, or hiring norms, and JOIN's local network is exactly the kind of help a first-time entrant actually wants. This is a **market-entry aid** pitch — meaningfully different from the stack-sprawl angle already used for Segment 3, which targets companies already drowning in multiple countries, not ones just arriving in one. Keep the two separate; don't conflate them in the same cell.
- **Backing:** the field exists (PredictLeads/TheirStack), currently unused anywhere in outbound.
- **Lead magnet:** a short "what's different here" note — top compliance/posting differences between their home market and the new one, personalized because both countries are already known from the signal itself.
- **Status: needs a build.**

### Evergreen 6 — Low LinkedIn applicant count

- **Signal:** a live posting underperforming — ideally against that company's own recent average, not a flat cutoff.
- **Why it matters:** visible, current distribution failure on one specific, named role.
- **Backing:** none yet — sourcing this at the scale outbound needs means scraping LinkedIn directly, a different footing than the job-board crawlers already running against open career pages. Needs a legal sign-off before it's a real build, not just an engineering estimate.
- **Lead magnet:** an "Applicant Pulse" line — "your last 5 roles pulled ~80 applicants each, this one's at 15."
- **Status: needs a legal answer first.**

## Sequencing recommendation

1. **Start Evergreens 1–3 in parallel.** All three already have live data and proven or AE-validated rationale — the only work is sourcing/piping, not building conviction.
2. **Scope Evergreens 4–5 next.** Moderate engineering lift, no new data source, can follow once 1–3 are moving.
3. **Resolve Evergreen 6 separately, on its own timeline.** Don't let it block the other five — it needs a Legal conversation before it's even an engineering estimate, and that conversation can run in parallel with everything else.

## Three asks

- **Ana:** can new-hire detection (Evergreen 3) be flagged continuously rather than as a manual one-off pull?
- **Guillermo:** can the funding + open-positions data already live inside the Q2 BoB / PredictLeads feed (Evergreens 1–2) be piped into cold-outbound list-building, or is it locked inside the AE pipeline?
- **Legal:** is scraping LinkedIn applicant counts at outbound-prospecting scale (Evergreen 6) something we can do at all?

## Seasonal overlay (not a 7th signal)

A DACH-specific content calendar sits on top of whichever evergreens launch first — costs nothing to maintain since it runs on fixed dates, not detection:

| When | What's happening | Amplifies |
|---|---|---|
| Now – spring 2027 | Ausbildung 2027 applications already open | Evergreens 3, 4 |
| 15–17 Sep 2026 | Zukunft Personal Europe (Cologne) — region's largest HR trade fair | All six — buyers already in evaluation mode |
| 1 Jan 2027 | Statutory minimum wage rises to €14.60 | Evergreens 1, 2 — cost-of-turnover framing |
| 11–12 May 2027 | Zukunft Personal Süd (Stuttgart) | All six, spring edition |

## Considered and set aside for now

Three additional signals came up in earlier research and were deliberately left out of this proposal to keep the pitch tight: TAS-attach on companies that already have an ATS ("Already Yours" — strong idea, no displacement fight, but a different sales motion worth its own conversation rather than folding into this six), a layoff-then-rehire cycle (needs a moderate new build pairing external layoff data with existing job-post data), and PE/M&A ownership change (weakest backing of the three — data availability isn't confirmed). Worth revisiting once this first six is running.

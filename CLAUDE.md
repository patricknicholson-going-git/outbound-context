# Outbound Context — JOIN

This directory holds distilled, de-conflicted context on JOIN's outbound sales-campaign function, built from the [Outbound Sales Context](https://app.notion.com/p/joinsolutions/Outbound-Sales-Context-39649e036cae810097a5f4fe697814a4) Notion tree on 2026-07-17. Read this file first in any session working on outbound — it's the map; the `context/` files are the detail.

**Why this exists:** the Notion tree accumulated real conflicts and stale pages faster than it was cleaned up (three restructures of the same cold cohort in ten days). This directory is the reconciled version — where Notion pages disagreed, these files say which one won and why. If you're about to state something as fact that isn't in here, check the live Notion page before repeating it, especially anything about campaign status — this space moves fast.

## What JOIN is doing right now (as of 2026-07-17)

Outbound was running for months without shipping — only 8 of 183 Instantly campaigns were ever active, and ~half of everything built in Lemlist never sent an email. The fix in motion: **Wave 1** (warm, launching now, two segments already on hand) + **Wave 2** (a disciplined 5-cell cold test cohort, DACH-only, restructured down from an original 11 cells on 2026-07-17 and not yet launched — pending sign-off from Guillermo and list-sourcing from Ana). Full detail: [`context/03-current-campaign-state.md`](context/03-current-campaign-state.md).

## Quick facts you'll need repeatedly

- **Product:** JOIN started as a TAS (job-board multiposting) and added ATS on top — TAS is the more mature, better-proven engine. Full USPs and the pricing correction (⚠️ "free forever" is being retired — never use that framing in new copy) in [`context/01-product-and-positioning.md`](context/01-product-and-positioning.md).
- **Segments:** the canonical model for outbound targeting is the Hex 8-archetype table (revenue × addressability data), not the two older org-wide ICP frameworks. Full segment/persona/buying-behavior detail in [`context/02-segments-and-personas.md`](context/02-segments-and-personas.md).
- **Tools:** Instantly (high-volume email), Lemlist (AE-run + GTM multichannel), Clay (enrichment, Audiences feature currently gated/unavailable), HubSpot (attribution is coarse — one generic outbound tag, no per-campaign granularity), legacy crawler → BigQuery. Known infra problems (41% of sending inboxes dead, an unlogged crawler bug, a pending Clay→Retool migration) in [`context/04-tools-and-infra.md`](context/04-tools-and-infra.md).
- **History:** several sophisticated plays (Point of View, Join for Startups, HelloWork, InfoJobs) were built in full and never launched, or paused deliberately — not failures, just never shipped. Don't propose reviving them without reading why first: [`context/05-history-and-lessons.md`](context/05-history-and-lessons.md).
- **Open questions:** seven unresolved strategic flags plus a gap analysis against external outbound research (trigger coverage, value-asset attachment, channel design). These need a human decision, not an assumption: [`context/06-open-questions.md`](context/06-open-questions.md).
- **Copy & messaging frameworks:** persona-level hooks/objections, funnel-stage messaging architecture, DACH tone/timing defaults, and A/B-testing method (distinct from JOIN's own proof points — don't cite this research's stats as JOIN capability claims) in [`context/08-copy-and-messaging-playbook.md`](context/08-copy-and-messaging-playbook.md).
- **Measurement & dashboard design:** KPI framework (demote open rate, promote positive reply/meeting/opportunity rates), the segment-vs-angle confounding warning for reading Wave 2 results, and data-source precedence when tools disagree, in [`context/09-measurement-and-dashboard-design.md`](context/09-measurement-and-dashboard-design.md).
- **Voice of customer:** real sales-call analysis (1,087 calls) — price *predictability* (not cheapness) is the #1 buying driver (66%), DACH loses deals to TeamTailor/Ashby+Personio specifically on price/analytics, and the biggest deal blocker (35%) is the prospect's own sign-off delay, not a JOIN objection. Corroborates two open flags in `06`. Full detail in [`context/10-voice-of-customer.md`](context/10-voice-of-customer.md).
- **Product roadmap:** which features are actually shipped and demo-safe (AI CV Parser, Custom Hiring Pipelines, Interviewer Pools, Messaging 2.0) versus explicitly not-yet-sales-safe (Interview Mode, JOIN API V3, Control Panel 2.0, Candidate Communication API — the roadmap tool itself says "do not reference to prospects yet" on these four). Corrects two wrong priority/timeline claims that were previously in `01`. Full sales-safety table in [`context/11-product-roadmap.md`](context/11-product-roadmap.md).

## Rules to follow without re-deriving them

1. **Don't cite Instantly's or Lemlist's self-reported pipeline/meeting numbers as fact.** They're demonstrably unreliable (Instantly claimed 4 meetings booked; HubSpot showed at least 17, plus 19 unaccounted Closed Won deals). Always prefer the reconciled numbers in `03-current-campaign-state.md` and `04-tools-and-infra.md`, or say the number is unverified.
2. **Don't use "free," "free forever," or "zero-cost" in new outbound copy.** The Standard tier only ever included 2 free jobs; a "Sunset freemium tier" initiative is actively retiring even that. Use [Product Positioning](https://app.notion.com/p/39e49e036cae8145a689f27640270e7f)'s current numbers instead (€49/mo vs. €300–1,000+/mo).
3. **Don't name `join_roi_calculator.xlsx` in outreach copy.** Its €30-vs-€40/slot bug is fixed (€40 is correct), but it still has a separate White-Collar €0 input gap. Offer a live walkthrough instead until it's rebuilt.
4. **Don't lead with an ATS-replacement angle for the 51–200 employee band without flagging the PMF caveat.** Nov 2025 data showed 0–29.9% ATS retention in that band (vs. 48–53% for TAS) — this is exactly why Segment 1's newest angle (D) leads with TAS, not ATS.
5. **Don't scale the InfoJobs/HelloWork "board-dependency" angle in FR/ES.** AE field research found the actual blocker to closing there is a *missing* integration, not competitive displacement — the current messaging argues the opposite of what would help sales.
6. **Enterprise (500+) is not a sequence candidate.** CAC math doesn't support it (afford €3,000 vs. a €10–20k realistic cost), and there's a live, unresolved tension between "integrate with Workday/SAP" and JOIN's stated migrate-don't-integrate direction elsewhere. Any Enterprise outreach is AE-led 1:1, not a campaign.
7. **The generic "vertical pitch" angle (14 Instantly campaigns, one template reused verbatim across every industry) is the highest-leverage rewrite target**, per both the internal audit and the DACH-specific live pull. If asked where to focus copy-improvement effort, this is usually the answer.
8. **Never reference Interview Mode, JOIN API V3, Control Panel 2.0, or the Candidate Communication API in outbound copy.** The product roadmap tool itself flags all four "not yet ready for sales conversations" / "do not reference to prospects yet." Full sales-safety table (including which roadmap items are fine to reference with "coming soon"-style framing versus fully demo-safe today) in `11-product-roadmap.md`.

## Generating or checking outbound copy

Use the `outbound-copy` skill (`.claude/skills/outbound-copy/SKILL.md`, checklist in [`context/07-copy-generation-rules.md`](context/07-copy-generation-rules.md)) rather than drafting copy freehand — it runs every draft through the hard-claims, brand-voice, proof-point, segment-fit, and format gates before showing it to you, so the back-and-forth of catching a banned claim or off-brand phrase after the fact shouldn't be necessary. It also QAs a pasted draft you already wrote. Works from this directory (open Claude Code here, or `cd` into it) since it's scoped to this project.

## Keeping this repo current

This directory is a git repo (`git init`'d 2026-08-14) specifically so context changes are diffable instead of silently overwritten — commit after every refresh, not just when it's convenient.

- **`sync-campaign-state` skill** — pulls live campaign status/metrics from Lemlist and Instantly via MCP into `sync/campaign-state-snapshot.md`. Read-only against `context/`; it never edits the narrative files itself.
- **`context-refresh` skill** — the actual staleness fix. Runs `sync-campaign-state`, cross-checks every `context/*.md` file against live tool state and the source Notion pages, drafts precise edits, flags anything that's a judgment call rather than a fact, and commits on approval. Run it every Monday (5 min minimum) and any time a session surfaces a fact that contradicts a file here — don't wait for the calendar if you already know something's wrong.

This directory went stale for three weeks (last touched 2026-07-28, no version tracking) before this section existed — that's the failure mode both skills exist to close.

## Where the full source material lives

- The frameworks, hooks, and rules from the three Deep Research reports are distilled into [`context/08-copy-and-messaging-playbook.md`](context/08-copy-and-messaging-playbook.md) and [`context/09-measurement-and-dashboard-design.md`](context/09-measurement-and-dashboard-design.md). Their full verbatim artifacts (all 32 ATS templates, six-step persona sequence scripts, SQL, warehouse schema field lists, wireframes, and both reports' legal/compliance sections) are **not** duplicated here — see the [Deep Research pages](https://app.notion.com/p/joinsolutions/Outbound-Sales-Context-39649e036cae810097a5f4fe697814a4) in Notion.
- Superseded/historical pages live under [Outdated Resources](https://app.notion.com/p/3a049e036cae81a093d8e8a01f7cfa95) in the same Notion tree — check there before assuming something was never tried.
- Run `context-refresh` (see above) the next time Wave 2 status changes materially, and on the weekly cadence regardless — don't let it go stale the way the Notion tree did.

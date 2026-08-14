# Tools & Infrastructure

Source: [Outbound Audit — July 2026](https://app.notion.com/p/39649e036cae812fba7edcce928ece52) and [Infra & Pipeline Verification](https://app.notion.com/p/39649e036cae81829d8dc71a04c202b8) (both 2026-07-07). Item 5 added 2026-07-24 from a Wave 2 working session.

## The stack

- **Instantly** — high-volume email. 183 campaigns built, only **8 currently active (5%)**.
- **Lemlist** — AE-run multichannel (email + LinkedIn + calls) plus some GTM-orchestrated DACH campaigns. 157 campaigns, ~85 of which are personal AE lists rather than strategic plays; roughly half of everything built in the last six months (74 of 143) never sent a single email.
- **Clay** — enrichment. Real waterfall (from the Connections page, broader than onboarding described): Apollo.io (3 connections), BetterContact, FullEnrich Mobile Phone, LeadMagic — a 4-provider chain. **Clay Audiences is currently gated behind a pricing tier and not enabled** for this workspace (confirmed by Clay support, not a self-serve toggle).
- **HubSpot** — CRM / attribution. **Only one outbound tag exists: `opportunity_source = "Push: Outbound Campaign"` — no per-campaign or per-tool granularity.** Don't expect to reconcile Instantly/Lemlist self-reported numbers against HubSpot with any precision until campaign-level tagging is built — this is a launch precondition for every Wave 2 cell.
- **Legacy job-board crawler → BigQuery** — a standing process sending ~4,000 emails/day across DE/AT/CH/NL/FR/ES (2 campaigns/country/week), coordinated via per-country Slack threads. Down from 100k+/month pre-Nov-2024 platform ban. The "Email Marketing – European Expansion" project meant to replace this has been stuck in "Definition" status since before its Jun 30 2026 deadline — the legacy process it should replace has never been formally sunset.

## The mature sourcing pipeline (Outreach Playbook Skill)

The most developed build lineage, powering HelloWork/InfoJobs/Apprentissage-style campaigns. 15-stage pipeline:

**Phase A (accounts):** crawl → manual tiering → Clay company-LinkedIn waterfall ($0.125/company, ~85% hit) → Sales Navigator import
**Phase B (prospects):** Vayne extraction → Clay match+filter (company-match, legal flag, competitor flag, HubSpot active-deal exclusion) → Claude `campaign-prioritizer` (Send Now/Wait/Skip)
**Phase C (enrich & send):** Clay email waterfall ($0.135/contact, ~47% hit) → Claude `enrichment-triage` → Clay+LeadMagic validation (~$0.02/candidate) → compiled send list → manual launch

**Economics:** ~$100 and ~3 hours per 500-prospect batch, 55–65% validated email coverage. Known limits (self-documented): coverage caps at 55–65%; `domain_reference.csv` is append-only; legal/competitor/HubSpot filtering stays inside Clay "until HubSpot MCP lands."

An older, distinct lineage exists too (Sales-Navigator-first, predates the crawler-driven one): Sales Nav + Vayne.io/PhantomBuster → Clay enrichment → Instantly/HubSpot execution.

**The consistent finding across both lineages: enrichment and list-building reliably get finished. Launching reliably doesn't.** If you're diagnosing why a play stalled, check whether it actually shipped before assuming the targeting or copy was wrong.

## Known infra problems (as of 2026-07-07 audit — verify current status before assuming these are fixed)

1. **41% of Instantly sending accounts are dead (34 of 82).** Two distinct causes: Azure AD deprovisioning on Outlook domains (discoverjoin.com: 8/9 dead) and OAuth token expiry on Google Workspace domains (attractwithjoin.com 7/9, recruitwithjoin.com 6/9 dead). No strategic decision needed — this throttles every active campaign's real reach and is fixable immediately.
2. **The "Deja Vu" crawler bug has never been logged as a bug.** A Retool workflow fails to delete leads from Instantly. The recurring "Launch Deja Vu" Linear ticket is a launch-checklist item, not a bug tracker — every instance has a blank description, zero comments, closed "Done." No Deja Vu/Retool/lead-deletion webhook exists in Instantly either — the bug lives entirely inside the Retool workflow, invisible from every other tool.
3. **Clay migration to Retool** — a hard **October 2026** deadline (legacy plan forces per-workflow-run pricing). Decision made (move to Retool) as of a 2026-07-03 meeting, but as of the 2026-07-07 audit, **zero execution had started and no Linear ticket existed.** Highest-blast-radius item on this list if it slips — the entire targeted-campaign enrichment motion breaks in ~3 months from the decision date.
4. **Database fragmentation strategy is undecided** (RevyOps, ~$500/month, vs. an in-house build) and is actively blocking other work — the team is deliberately holding off on new automation until this resolves.
5. **A Hex-based activity-tracking database is planned** to consolidate Lemlist + Instantly activity data — the current candidate for both closing the Deja Vu bug's downstream effect (#2: undeleted Instantly leads corrupt tracked activity state) and fixing the tracker gaps already found in the Notion "Campaign Reporting" DB (no segment-confounded-vs-comparable flag, Instantly's unreconciled self-reported pipeline numbers feeding straight into DB fields, no structured objection/meeting-quality properties, Hex-segment filtering requiring free-text parsing instead of a clean property). As of 2026-07-24 this is at a **full-audit-and-define stage — not yet built.** Don't cite it as a working fix; check current build status first.

## HubSpot pipeline reality check (why you shouldn't trust self-reported numbers)

- Text search for "apprentissage" returns only 2 deals, both from **Sept 2025** (8 months before the campaign existed), both €0, sourced from unrelated pushes — **zero deals exist tied to the Contrat d'Apprentissage campaign by name**, despite Instantly claiming $33k in "opportunities" against it.
- Real outbound baseline since Jan 7, 2026: **44 deals, ~€39.5k total.** Restricting to the apprenticeship campaign's actual window (since May 1): 34 deals but only ~€3,200 — and the deal names are mixed German/Spanish/generic SMB, not French apprenticeship targets, so even the count (34 ≈ Instantly's claimed "33") is likely coincidental, not a match.
- **Enterprise (250+) outbound deals: essentially zero.** Of 44 outbound-tagged deals, only one traces to a 250+ company (Neoen, 461 employees, €13,000, Closed Lost).
- Meanwhile the Outbound Re-Ramp Plan's own cross-check found the opposite direction of error too: Instantly's self-reported "4 meetings booked" undercounted — HubSpot showed at least **17** real meetings, plus **19** Closed Won deals nobody had previously accounted for. **Conclusion: the tracking gap cuts both ways — it hides real wins as often as it inflates fake ones. Treat any single-source number as unverified until cross-checked.**

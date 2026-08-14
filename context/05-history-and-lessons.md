# History & Lessons — What Was Tried, and Why It Didn't Ship

Source: [Historical Campaigns & Playbooks](https://app.notion.com/p/39649e036cae81fca885e10821092dc9), [Infra & Pipeline Verification](https://app.notion.com/p/39649e036cae81829d8dc71a04c202b8), [Outbound Audit](https://app.notion.com/p/39649e036cae812fba7edcce928ece52) (all 2026-07-07).

**Purpose of this file:** before proposing "let's revive X" or "why hasn't anyone tried Y," check here — most obvious ideas were already built, and usually paused deliberately rather than abandoned by accident.

## EU Pay Transparency Directive (Jan 2026)

Inbound + outbound gated-content campaign (lead magnet PDF + landing pages in EN/DE/ES/FR) tied to the EU pay-transparency deadline. Form conversion once a visitor lands was solid (~25%), but automated nurture underperformed badly — only 2 replies from 35 sends, attributed to a "book a call" CTA placed too early. **JOIN's own campaign-review doc concluded: "Outbound + a compliance deadline is the winning motion."** The deadline (June 7) has now passed, so **don't reuse this angle as-is** — it needs a new compliance hook, not a copy-paste.

## HelloWork (AE: Sam Husson)

Hook: HelloWork lost Indeed access; JOIN still publishes to Indeed + 250 boards. 13,550 companies crawled/enriched, 2,215 decision-makers found. **Status: crawler built and ready, but only a few prospects ever sent to Lemlist; Instantly campaigns were "to be set up"** — never launched at scale.

## InfoJobs

The Notion brief was a near-verbatim copy-paste of the HelloWork page — confirms it was never actually a finished, InfoJobs-specific brief. 3,546 accounts tiered, but only 49 ever contacted (1.4%). Linear notes a real technical blocker: **the InfoJobs crawl failed for Spain (CAPTCHA-blocked)** — this is an execution/infra issue, not a strategy rejection.

## Join for Startups (J4S)

Funding-signals-first sourcing (funding recency + headcount + job openings + industry match scoring). 1,253 companies, 3,307 contacts, fully built and enriched. **Status at last edit: "Partner Campaigns to Be Launched"** — confirms list-building was complete and launch simply never happened. Paused deliberately (2026-07-03 meeting): acquiring funding-signal data from Harmonic/Crunchbase/Pitchbook wasn't prioritized over revenue-generating work. **Don't propose reviving without a resourcing decision on that data source first** — the play itself isn't the blocker.

## Recently-Hired HR Director trigger

**JOIN's best-performing angle ever run (11.3% reply, FR/SP)** — and yet it has no dedicated Notion brief, unlike every other play. No sourcing/tiering/performance data was ever properly captured. This is now the "new-in-role HR/People hire" trigger reused in Wave 2 cells 1A and 3A — worth remembering that the historical version of this play was never really documented, so don't assume more institutional knowledge exists about it than actually does.

## "Point of View" outbound play

The most sophisticated methodology ever built here: a documented framework (signal checklist → 4–7 touch Claude-generated sequence → structured research → executive summary → a "3 Whys" hook). **Confirmed paused in Q1 2026 (via a 2026-07-03 meeting): personalized outreach at the HR-Director level required excessive time for the volume of results yielded.** No live sequence exists anywhere (Instantly, Lemlist, HubSpot all checked) — a deliberate pause, not a mystery or an oversight. Don't propose this exact approach again without addressing the per-lead time cost that killed it.

## Email Marketing – European Expansion

Meant to replace the legacy standing cadence (crawler runs monthly/daily execution, leads pulled twice-weekly from a Retool "Qualified Leads" view, ~4,000 emails/day across DE/AT/CH/NL/FR/ES). Stuck in "Definition" status past its own Jun 30 2026 deadline — the legacy process it was meant to replace has never been formally sunset, so it's still running in parallel, undocumented as a going concern.

## The consistent pattern across all of the above

**Enrichment and list-building reliably get finished. Launching reliably doesn't.** Every play above followed the same shape: real research, real sourcing, sometimes genuinely sophisticated methodology — and then it stalled at the last step. If a play looks abandoned, the first question to ask is "did it actually launch," not "was the idea wrong."

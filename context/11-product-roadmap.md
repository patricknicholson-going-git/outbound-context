# Product Roadmap — Sales-Safety Reference

Source: `join-roadmap-2026-06-18 (6).html` — Patrick's internal roadmap tool, built directly from Linear, snapshot dated 2026-06-18 (today marker in the file: 2026-06-11, so read as a few days stale at capture). Not a Notion page — this is the artifact the Master Sales Deck's own sourcing notes referred to as "Patrick's live product roadmap tool (HTML export, 2026-06-18)" without the outbound-context repo actually having a copy of it until now.

**Why this file exists:** several roadmap items carry an explicit, binary instruction baked into the source tool itself — "AEs: do not reference this to prospects yet" / "not yet ready for sales conversations" — sitting alongside items that are fully shipped and actively demo-safe. That distinction wasn't captured anywhere else in this repo, and `01`'s old "headline roadmap items" list turns out to be wrong on both priority and sales-safety for the two items it named. Copy-generation (the `outbound-copy` skill, `07`'s Gate 1) needs this table, not the old list.

## ⚠️ Correction to `01-product-and-positioning.md`'s old roadmap section

The previous "Product roadmap (headline items)" list named four items. Checked against the actual roadmap:

- **"Offers & E-Signature" — HIGHEST priority, Q1'26"** was wrong on both counts. The real item is **"Offers"** (Mordor team), explicitly **medium priority**, status `in_progress` but only **5% complete** ("M1 Offer Preparation is just starting"), running Apr–Jun 2026. No e-signature component mentioned anywhere in the roadmap — that may have been an aspirational scope note that didn't survive into the actual build.
- **"Interview Mode / AI Notetaker" — HIGHEST priority, Q1–Q2'26"** was also wrong on both counts. The real item is in `definition` (scoping) at **5% progress**, targeting **Q3 2026**, and the roadmap tool itself says explicitly: *"Not yet ready for sales conversations... AEs: do not reference this to prospects yet."* Treating this as a HIGHEST-priority near-term item (as `01` did) risked it surfacing in copy before it should.
- **"Gmail & Outlook Integration"** and **"Conversational analytics (AI assistant)"** — neither appears anywhere in the current 5-team, ~20-initiative roadmap. The closest match is Interviewer Pools' existing (shipped) calendar sync via Cronofy to Google Calendar/Outlook, which is about *interview scheduling*, not email. These two items look stale or renamed; don't cite either until reconfirmed.

**How to apply:** don't use `01`'s old roadmap bullets. Use the sales-safety table below.

## ⚠️ Open discrepancy: job board count

`01`'s TAS USP #1 and `07`'s Gate 3 proof-point list both cite **"15+ free + 250+ premium/niche boards"** as an approved, headline proof point. This roadmap's Jedis team (the team that owns multiposting) describes their current capability as **"one-click distribution to 30+ job boards including Indeed, Stepstone, LinkedIn, Xing, and regional boards across DE, AT, CH, FR, ES."**

30+ and 250+ are not the same claim. Possible explanation: 30+ may be the count of boards with a *direct, JOIN-engineered integration* (matching `01`'s separate claim that JOIN uses "direct API integrations, not middleman feeds"), while 250+ may include boards reached through a broader marketplace/inventory layer that doesn't require dedicated engineering per board. That's a plausible reconciliation, not a confirmed one — **don't resolve this by picking a number silently**. Flag to whoever owns the TAS board-count claim before the next time it's used in new copy; it's cited constantly (Gate 3, TAS USP #1) and a wrong number here is a hard-claims-gate-level risk.

## Sales-safety quick reference

| Initiative | Team | Status | Progress | Target | Sales-safe? |
|---|---|---|---|---|---|
| AI CV Parser | Thunder | Shipped | 92% | Live | ✅ Yes — explicit objection-handling framing below |
| Custom Hiring Pipelines | Tibidabo | Shipped | 90% | Live | ✅ Yes — "#1 most-requested ATS feature in 2025 surveys," usable in competitive demos |
| Interviewer Pools | Tibidabo | Shipped | 95% | Live | ✅ Yes — strong demo moment for 10+ interviews/week teams |
| Messaging 2.0 | Mordor | In progress | 99% | Live | ✅ Yes — essentially shipped |
| Skello Hired→Employee Sync | Jedis | Shipped | 88% | Live | ✅ Yes — partnership demo moment, hospitality/retail |
| Jobs 4.0 (Application Form Builder) | Thunder | In progress | 68% | Jul 2026 | ✅ Framed as "coming," not yet fully shipped |
| Workflow Automations | Tibidabo | In progress | 55% | Sep 2026 | ✅ Framed as differentiator, but M2+ still building |
| Candidate Table | Mordor | In progress | 73% | Jun 2026 | ✅ Yes, for the shipped search portion (M1) |
| Infojobs Integration (Spain) | Jedis | In progress | 68% | Jul 2026 | ⚠️ "Coming soon" framing only — do not commit to a date |
| Indeed Enterprise Sub-accounts | Jedis | In progress | 58% | Jul 2026 | ⚠️ Roadmap framing only for enterprise deals |
| WorkOS Enterprise SSO | Thunder | Discovery | 8% | H2 2026 | ⚠️ "H2 2026 roadmap" framing only — never commit to a specific date |
| Google For Jobs Optimisation | Platform | Backlog | 0% | Sep 2026 | ⚠️ Don't claim the fix is live; current indexing has known gaps |
| Offers | Mordor | In progress | 5% | Jun 2026 (early) | ⚠️ Medium priority, just starting — don't oversell as imminent |
| Marketplace & Job Postings | Jedis | In progress | 14% | Dec 2026 | ⚠️ Internal infra, not really a customer-facing proof point |
| XML Feed Integrations | Jedis | In progress | 65% | Jun 2026 | ❌ Explicitly "not a selling point" — ops reliability only |
| Candidate Block & Application Limit | Mordor | In progress | 15% | Jun 2026 | ❌ Low priority, not a selling point |
| Interview Mode (AI notetaker) | Tibidabo | Definition | 5% | Q3 2026 | ❌ **"AEs: do not reference this to prospects yet"** |
| JOIN API V3 | Jedis | In progress | 5% | Sep 2026 | ❌ **"Not yet ready for sales conversations"** — "coming H2" signal only |
| Control Panel 2.0 | Platform | Discovery | 5% | Dec 2026 | ❌ **"Not ready for sales conversations"** |
| Candidate Communication API | Platform | Discovery | 5% | Nov 2026 | ❌ **"Not customer-facing yet"** |

## Per-team detail, with usable framing

### Thunder — ATS: Candidate & Jobs
Owns candidate-facing apply flow and the employer job editor.

- **AI CV Parser** (shipped, 92%): candidates upload a CV, JOIN auto-fills their profile (Gemini AI) instead of 15–20 minutes of manual entry on mobile — now under 2 minutes. Roadmap's own framing: *"Strong selling point for high-volume TA teams (50+ hires/year)... Use as a counter to the 'your application takes too long' objection — especially effective with retail, logistics, and hospitality segments."* This resolves the standing "AI CV Parser status needs re-check" flag from the Master Sales Deck review — confirmed shipped and sales-safe, with a specific segment fit (retail/logistics/hospitality) worth folding into Segment-2-style copy.
- **Jobs 4.0** (in progress, 68%): employer-configurable application forms and screening questions, no dev ticket needed. Framing: closes a gap vs. Greenhouse and Lever on screening flexibility; unlocks "knockout question" functionality mid-market prospects frequently request.
- **WorkOS Enterprise SSO** (discovery, 8%): resolves the standing "SSO date needs re-check" flag — confirmed early discovery, H2 2026 target, explicit instruction to use "H2 2026 roadmap" framing and never commit to a date. Framed as a hard blocker for enterprise deals >€20k where IT/security requires SSO.

### Tibidabo — ATS: Hiring Workflows
Owns the employer-side pipeline: moving candidates through stages, scheduling, hiring teams. Roadmap's own framing: "the two features most frequently cited in win/loss" are custom pipelines and interview scheduling.

- **Custom Hiring Pipelines** (shipped, 90%): unlimited custom stages, "#1 most-requested ATS feature in 2025 customer surveys." Framing explicitly names use "in ATS demos and competitive deals vs. Personio and Greenhouse" — note this is internal AE-facing competitive positioning, not a green light to name Personio in cold outbound copy (that's still gated by `06`'s open flag on the Personio relationship scope).
- **Interviewer Pools** (shipped, 95%): scheduling drops from hours of back-and-forth to one click for teams running 10+ interviews/week.
- **Interview Mode** (definition, 5%, Q3 2026 target): AI interview notetaker. **Not sales-safe** — explicit instruction not to reference to prospects.
- **Workflow Automations** (in progress, 55%): automated pipeline triggers and stage-based emails, framed as a mid-market/enterprise differentiator against Personio Recruiting and Greenhouse on HR admin burden.

### Jedis — Multiposting & Job Board Integrations
Owns the "post once, reach everywhere" engine. Current stated reach: 30+ boards (see the board-count discrepancy flag above).

- **Skello Hired→Employee Sync** (shipped, 88%): marking Hired in JOIN auto-creates the employee record in Skello — a partnership demo moment, strong in hospitality/retail.
- **Infojobs Integration (Spain)** (in progress, 68%, target Jul 2026): required for Spain, where Infojobs has ~60% market share. "Coming soon" framing only with Spanish prospects, no date commitment. Cross-reference `07` rule 4 (InfoJobs/HelloWork messaging) — this is about closing a genuine missing-integration gap, consistent with the AE field finding that a missing integration (not competitive displacement) is the real FR/ES blocker.
- **Indeed Enterprise Sub-accounts** (in progress, 58%): lets enterprise customers keep their own branded Indeed page and premium credits instead of losing them on switching to JOIN.
- **XML Feed Integrations** (in progress, 65%): explicitly "not a selling point" — ops reliability work only, reduces silent posting failures.
- **JOIN API V3** (in progress, 5%): rebuilt public API. **Not sales-safe** yet — use only as a vague "coming H2" signal with integration-heavy enterprise prospects, never specifics.

### Mordor — ATS: Candidate Experience & Engagement
Owns recruiter-candidate communication, the candidate table, and offers.

- **Messaging 2.0** (in progress, 99%): real-time in-platform messaging with CC and activity logs — essentially shipped, keeps communication off personal email/WhatsApp.
- **Candidate Table** (in progress, 73%): search (M1) fully shipped; export/filtering polish (M2) at 47%.
- **Offers** (in progress, 5%, medium priority): structured offer creation and delivery from inside JOIN, closing the hiring-loop-in-one-place argument. Very early — M1 "just starting." Don't oversell as imminent.
- **Candidate Block & Application Limit** (in progress, 15%, low priority): not a selling point, a trust/safety control.

### Platform / EPD — Core Platform & Discovery
Owns candidate discovery/SEO, the employer control panel, and integration APIs. Roadmap's own framing: "Platform work tends to be invisible until it's missing."

- **Google For Jobs Optimisation** (backlog, 0%, target Q3 2026): fixes known structured-data gaps causing some active jobs to not appear in Google search. Once live, supports "JOIN reaches candidates you don't pay for" positioning — but it's not live yet, don't claim the fix as current.
- **Control Panel 2.0** (discovery, 5%): redesigned employer analytics/reporting. **Not sales-safe.**
- **Candidate Communication API** (discovery, 5%): lets employers/integrations trigger candidate messages programmatically at custom workflow stages. **Not customer-facing yet.**

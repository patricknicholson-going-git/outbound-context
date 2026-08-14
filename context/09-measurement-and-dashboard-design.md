# Measurement & Dashboard Design — External Research Framework

Source: [Dashboard Design for an Outbound Lead Generation Engine](https://app.notion.com/p/3a049e036cae812382d9cf70da59930e) (ChatGPT deep-research report provided by Patrick, July 2026). Full SQL, warehouse-schema field lists, alerting pseudocode, and wireframes stay in Notion — this file distills the frameworks and numbers that should actually shape how Wave 2 is measured.

**Why this matters now:** it's the missing piece behind a problem [04-tools-and-infra.md](04-tools-and-infra.md) already flags — HubSpot has only one generic outbound tag and no per-campaign granularity, and Instantly/Lemlist self-reported numbers don't reconcile with it. This report is a ready-made target architecture for fixing that, not just a diagnosis of why it's currently broken.

## The core warning for Wave 2 specifically

**Don't treat the 5-cell cohort as a simple league table unless segment and angle are disentangled.** If a cell mixes a different segment *and* a different angle from its neighbours, performance differences are confounded — you can't tell whether a win came from the segment or the message. The correct framing is a **blocked exploration phase**: segment as a control factor, angle varied within segment where possible. Every campaign should carry a visible flag for whether it's "segment-confounded" or "angle-comparable" before anyone reads the results as a ranking.

This is a stronger, more specific version of the "realism check" already in [03-current-campaign-state.md](03-current-campaign-state.md) — it's not just that list sizes are small, it's that the comparison itself may not be valid without controlling for segment.

## KPI framework — what to promote, what to demote

**Primary metrics** (decision-grade): deliverability-adjusted positive reply rate, meeting booked rate, meeting held rate, opportunity creation rate, pipeline per 1,000 targeted prospects, deliverability rate, hard bounce rate.

**Demoted to diagnostic-only:** open rate. Apple Mail Privacy Protection and Google/Microsoft privacy changes have made opens unreliable — don't use open rate to decide a winner, only to spot a tracking anomaly (e.g. opens collapse while delivery/clicks stay stable).

**Split "interesting" from "commercially qualified":** a positive reply is not the same signal as a booked meeting, which is not the same as a held meeting, which is not the same as an opportunity. Track the *ratio* between adjacent stages, not just each stage in isolation — a cell can win on reply rate and still not be the strategic winner if meeting or opportunity efficiency is worse.

| KPI | Formula | Use |
|---|---|---|
| Deliverability-adjusted positive reply rate | positive replies ÷ delivered recipients | Primary angle-fit measure, email |
| Meeting efficiency | meetings booked ÷ positive replies | "Interesting" vs. "commercially qualified" |
| Held-meeting efficiency | meetings held ÷ meetings booked | Calendar quality, qualification discipline |
| Opportunity efficiency | opportunities created ÷ meetings held | Best test of meeting quality |
| Pipeline per 1,000 | 1000 × pipeline amount ÷ targeted recipients | Compares cells of uneven size — directly useful across Wave 2's 200–500-per-cell lists |
| Negative signal rate | (negative replies + unsubscribes + complaints) ÷ delivered or messaged recipients | Stop-loss metric |

**If an angle has a slightly lower reply rate but clearly better meeting quality and opportunity conversion, the dashboard should surface it as the strategic winner — not the reply-rate leader.** Worth stating explicitly given how easy it is to default to "whichever cell replied most."

## Deliverability thresholds (operational defaults, not all officially codified)

| Metric | Suggested threshold | Status |
|---|---|---|
| Gmail spam rate | Red above 0.30% | Official Google threshold |
| Hard bounce rate | Amber >2%, red >4% | Operational default |
| Complaint rate | Amber >0.1%, red >0.2% | Operational default |
| Unsubscribe rate | Amber >1.0% per email step | Operational default |

Given [04-tools-and-infra.md](04-tools-and-infra.md) already documents 41% of Instantly sending accounts as dead, these thresholds are a reason to fix sender health *before* trusting any Wave 2 reply-rate comparison — a cell that looks weak could just be sending from a degraded domain.

## Experiment design — how to read early Wave 2 results honestly

- **Hold segment constant, randomise 2–4 message angles within segment; keep sequence length/channel order constant unless that's the explicit thing under test.** If pure randomisation isn't possible (as with Wave 2's fixed cell design), fall back to model-based adjustment — logistic regression controlling for segment, company size, industry, country, channel order — rather than reading raw cell-to-cell differences at face value.
- **Use fixed-horizon rules (predetermined sample size, no mid-test peeking) for any decision that reallocates real budget or rep capacity.** Sequential/continuous monitoring is fine for risk controls (bounce/complaint spikes) but not for picking a winning angle early.
- **Illustrative sample sizes** (80% power, 5% alpha): a lift from 2%→4% positive reply rate needs ~1,110 delivered recipients per arm; 5%→8% needs ~1,046/arm. Opportunity-level metrics need far more volume to decide on — this is exactly why the recommendation is to judge Wave 2's first round on replies and meetings, not on opportunities created.
- **Decision rules:** safety-stop immediately on a deliverability breach (e.g. Gmail spam rate >0.3%); keep exploring while confidence intervals still overlap or volume is below the required sample size; only promote/reallocate when a cell wins on the stage-appropriate primary KPI with adequate volume **and** at least non-inferior held-meeting rate — don't fully promote on reply rate alone if meeting efficiency is worse.

## Data source precedence (for when tools disagree — ties directly to CLAUDE.md rule 1)

1. **CRM (HubSpot)** — authoritative for pipeline, opportunity stage/amount, final commercial outcome.
2. **Sales-engagement platform (Instantly/Lemlist)** — sequence configuration, step logic, reply/touch telemetry — but not revenue truth.
3. **ESP + mailbox diagnostics** — deliverability and reputation signals (sends, bounces, complaints).
4. **LinkedIn** — partially observable; best data via CRM logging or Sales Navigator sync, which refreshes only once daily — don't over-react to same-day LinkedIn swings.
5. **Product/web analytics** — downstream behaviour after a touch (landing page, signup, demo request).

This is the formal version of the existing rule "don't trust Instantly/Lemlist self-reported numbers" — the reason isn't that those tools lie, it's that they simply aren't the source of truth for revenue outcomes; HubSpot is, once campaign-level tagging exists (already flagged in [03](03-current-campaign-state.md) as a launch precondition).

## Qualitative signal capture

Numeric outcomes alone can't explain *why* a segment or angle works. Capture three parallel modes: **structured tags** (required dropdowns on meeting/opportunity/disqualification records — most reliable for meeting quality and no-op reasons), **machine classification** (light NLP on reply text), and **free-text notes with periodic extraction** (preserves nuance). Minimum useful tag set: reply sentiment (positive/neutral/objection/unsubscribe), objection theme (no priority, bad timing, budget, incumbent tool, no authority), and a meeting-quality label (curiosity-only vs. real pain confirmed vs. strong champion) — this last one is what would let Wave 2 tell "1A replied well but meetings were low-quality" apart from "1A replied well and meetings converted."

## Reporting cadence

- **Daily:** operational only — deliverability, data freshness, safety alerts, campaign pacing.
- **Weekly:** the real optimisation review — campaign/segment comparisons, meeting quality, emerging objection patterns. This is the right cadence for angle decisions (balances volume against recency).
- **Monthly:** sourced/influenced pipeline, opportunity conversion, win/loss patterns, channel efficiency, whether new automation/segments belong in the next cycle.

Suggested review structure: **Health → Performance → Quality → Decision → Design next test**, preserving one clear factor of variation between rounds where possible — directly applicable to how a Wave 2 confirmation round (mentioned in [03](03-current-campaign-state.md)) should be run once a cell shows a signal.

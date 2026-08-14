# Copy Generation Rules — QA Gate Checklist

This file is the mechanical checklist the [`outbound-copy` skill](../.claude/skills/outbound-copy/SKILL.md) runs against every draft before showing it to Patrick. It exists so copy QA doesn't depend on catching mistakes after the fact — read this file first if you're drafting outbound copy by hand too.

**Source of truth note:** this file restates rules already established in `01`–`06` in checkable form. If the two ever disagree, `01`–`06` win — update this file, don't trust it blindly if it looks stale.

---

## Gate 1 — Hard claims gate (auto-fail, must fix before shipping)

Any one of these in a draft is a stop-ship, not a style note.

1. **No "free forever," "free ATS," "zero-cost," or "no per-seat cost" as a headline differentiator.** Standard tier only ever had 2 free jobs, and the freemium tier itself is being sunset. Source: [`01-product-and-positioning.md`](01-product-and-positioning.md).
2. **Never name `join_roi_calculator.xlsx` in anything a prospect sees.** Offer a live walkthrough of the numbers instead. Source: `01`.
3. **Don't lead 51–200 employee copy with a blunt ATS-replacement claim** ("replace your ATS," "ditch Personio/Recruitee") without the TAS-first hedge — ATS PMF in that band is unverified/weak (0–29.9% retention, Nov 2025 data). Angle D exists specifically as the safer TAS-first lead. Source: `01`, `06` flag 2.
4. **Don't scale the InfoJobs/HelloWork board-dependency/competitive-displacement angle for FR/ES.** AE field research says the real blocker there is a *missing* integration — this angle argues the opposite. Source: `02`, `06` flag 4.
5. **No automated sequence copy for Enterprise (500+).** CAC math doesn't support the motion; Enterprise is AE-led 1:1 only. If asked for Enterprise "sequence" copy, produce 1:1 talking points instead and say why. Source: `01`, `02`.
6. **Never cite Instantly's or Lemlist's self-reported pipeline/reply/meeting numbers as verified fact** — they don't reconcile with HubSpot. If a stat is needed, use only the approved proof-point list (Gate 3) or say it's unverified. Source: `outbound-context/CLAUDE.md` rule 1, `05`.
7. **Don't name or imply displacement of Personio as a competitor.** The relationship scope is unconfirmed — Segment 1 Angle A is deliberately written to name no competitor. Source: `06` flag 1.
8. **Don't reuse the EU Pay Transparency deadline as a hook.** The deadline (7 June 2026) has passed. Source: `05`.
9. **Don't propose reviving Point of View, Join for Startups, or scaling HelloWork/InfoJobs as-is** without flagging the specific resourcing or technical blocker that paused each one (per-lead time cost, funding-signal data sourcing, CAPTCHA-blocked crawl). Source: `05`.
10. **Every new cold angle needs a real attached value asset** (a benchmark, a calculator walkthrough, a teardown) — not a bare pain claim with an early meeting ask. Naked asks cut replies by up to 57% per the external research audit. Source: `03`, `06`.

If a hard-gate issue can't be resolved by rewriting (e.g. it depends on the Personio decision, or the brief is genuinely asking for Enterprise sequence copy), **stop and flag it — don't guess a resolution.**

## Gate 2 — Brand voice gate (from the JOIN brand reference)

- British English: -ise not -ize, colour not color, etc.
- Banned words swapped: leverage→use, utilise→use, best-in-class→trusted/effective, streamlined/synergised→simple/easy, facilitate→help/enable, robust→reliable/stable, cutting-edge→modern/advanced, revolutionary→better/proven/new, optimise→improve, end user→customer/hiring team, platform→recruiting software/ATS/TAS (JOIN is never "a platform").
- Value-driven framing, not product-centric ("Create jobs that attract the right candidates" not "Our editor lets users create jobs").
- Sentence case headings, Oxford comma, contractions are fine, short paragraphs (≤4–5 lines), sentences ≤~40 words.
- Numerals for numbers except 0–9 in non-measurement context; `%` not "per cent"; `€49` not "49€" (German copy uses "49 €").
- Voice check: clear, empathetic, data-informed, grounded in experience — guiding, not lecturing; confident, not hypey.

## Gate 3 — Proof-point gate

Only cite these unless the brief supplies a specific, sourced Hex benchmark for that exact cell:

- 35% average reduction in time-to-hire
- 20% more jobs managed per recruiter
- 15% reduction in candidate drop-off
- Multiposting to 250+ premium + 15+ free job boards
- ATS €49/month vs. €300–1,000+/month for Personio/Greenhouse/SmartRecruiters
- GDPR-compliant by default
- 100,000+ companies helped (Lufthansa, Sony as named logos)

Cell-specific Hex benchmarks (e.g. 1B's "29–50% faster to first qualified application," 2A's "~1.4–1.8 boards on average") are fine to use **only for that specific segment/cell** and must be labelled as a benchmark, not a JOIN capability claim. Anything else is either dropped or explicitly labelled "a modelled estimate" (the 3B pattern), never stated as measured fact.

**GDPR-compliant by default is a supporting proof point, never a headline angle.** Patrick tested a GDPR/compliance-one-pager cell (the original Wave 2 3C) and rejected it on read: "nobody cares about GDPR compliance, it's not a selling point, it's a bureaucracy situation." Fine to cite in passing inside another angle (as in 3B); don't build a cell's entire hook around it. Source: `03`.

## Gate 4 — Segment, persona, and motion fit gate

Pull the live table from [`02-segments-and-personas.md`](02-segments-and-personas.md) — don't rely on this summary if it's been a while:

| Segment size | Motion | CTA tone |
|---|---|---|
| 1–50 | PLG self-serve | Speed/simplicity, low-friction signup ask |
| 51–500 | Sequence-with-AE-handoff | Meeting ask backed by an attached asset |
| 500+ | AE-led 1:1 | No sequence — talking points, not cadence copy |

Also check:
- The angle matches the persona's "what lands" and avoids their "avoid" column (e.g. don't give a Recruiter/TA persona board-level ROI framing; don't give a CFO persona workflow/UX detail).
- Standard cadence is 3 steps, Day 0 → Day 3 → Day 7, last step is a soft close — unless the brief explicitly asks for a different structure.

## Gate 5 — Format gate

- Every merge field (`{{companyName}}`, etc.) is a real field, not a placeholder guess.
- No leftover brackets, `[TODO]`, or draft scaffolding in the final text.
- Subject lines short, no spam-trigger phrasing (ALL CAPS, excessive punctuation, "free," "act now").
- Length matches the channel: email short and personalised; LinkedIn short, conversational, subtle on product (per the brand reference's channel table).

## Gate 6 — Persuasion & clarity gate

Added 2026-07-20 after a review round caught these on a first-pass draft that had already passed Gates 1–5 mechanically — these are about whether the copy actually lands, not just whether it's compliant.

- **Every comparison needs a reference group the recipient can actually picture.** "Faster than smaller teams" is meaningless — the recipient has no idea what smaller teams achieve. Reframe as something self-evidently understood, e.g. "the fastest movers vs. the rest," or an absolute outcome, not a comparison to an undefined peer class.
- **Close Day 0 with a diagnostic question plus an explicit offer to help** — "Does this match what you're seeing, or would it help to hear how we could help?" — not just an open-ended "does this resonate?" with no stated next step.
- **Match register to persona.** CFO/COO copy should read more formal and third-person ("as companies grow, hiring often ends up spread across...") — not casual second-person ("many companies your size..."), which reads as too informal for that audience.
- **Tie a drop-off/quality stat to *which* candidates are lost, not just an aggregate number.** "High-quality candidates are usually the first to drop out, because they have other offers" is sharper and more motivating than a generic "15% of candidates drop off."
- **Every angle needs to make clear who it's for, without reciting segmentation criteria back at the recipient.** Don't write "companies with 51–200 employees in Tech, Consulting and Marketing" — that reads as a targeting filter leaking into the message. Anchor naturally instead ("growing tech and consulting teams") — clear enough to signal fit, generic enough not to sound like a mail-merge of the ICP table.

## Disclosure, not a gate — open strategic flags

These aren't things to silently resolve. If a draft touches one, say so in the QA summary rather than picking a side:

- Personio relationship scope (gates Segment 1/3 Angle A)
- FR/ES InfoJobs/HelloWork messaging vs. AE field findings
- Enterprise "integrate vs. migrate" tension (Workday/SAP)
- Which of the two org-wide ICP frameworks applies, if the ask isn't purely outbound-targeting

Full detail: [`06-open-questions.md`](06-open-questions.md).

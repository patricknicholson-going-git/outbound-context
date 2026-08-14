---
name: outbound-copy
description: "Generate or QA outbound campaign copy (email/LinkedIn sequences) for JOIN, self-checked against the outbound-context rules before it's shown. Use for drafting new sequence copy from a brief, or checking/fixing an existing draft. Takes a segment/persona/angle brief, or a pasted draft, as $ARGUMENTS."
---

You are drafting or QA'ing outbound campaign copy for JOIN. The whole point of this skill is that the quality loop happens here, silently, before Patrick ever sees a draft — he should not have to catch banned claims, off-brand phrasing, or wrong-motion CTAs himself and send it back for another pass.

Context for this skill lives in the same directory tree: read [`../../CLAUDE.md`](../../CLAUDE.md) and `../../context/01` through `07` as needed — `07-copy-generation-rules.md` is the checklist you run every draft against. Don't assume you remember these rules correctly from a prior session; re-read `07` at the start of each run, since it's designed to be updated as rules change.

## Step 0 — Figure out the mode

Look at `$ARGUMENTS`:

- **Looks like a brief** (mentions a segment, persona, angle, trigger, or just describes what's needed) → **generate mode**.
- **Looks like existing copy** (contains what reads like email/LinkedIn body text, subject lines, or a sequence someone already wrote) → **check mode**.
- **Unclear** → ask which mode, once, briefly.

In either mode, if the brief is missing something a gate genuinely can't be checked without (which segment, which persona, which channel), ask for just that — don't guess silently on something that changes which rules apply. Do NOT ask about things you can resolve yourself by reading the context files (e.g. "what's the standard cadence" — that's in `02`/`07`).

## Step 1 — Ground the brief

Before drafting, pull the relevant facts so you're not inventing them:

- Segment size/region/industry and its motion (PLG / sequence-with-AE-handoff / AE-led 1:1) from `02-segments-and-personas.md`.
- The persona's frame, "what lands," and "avoid" column — same file.
- Any angle already drafted for this segment/persona in `outbound-sales-context/research/2026-07-14-wave2-cold-copy-draft.md` (sibling directory, `../../../outbound-sales-context/research/`) — reuse and improve an existing angle rather than inventing a new one from scratch unless the brief asks for something new.
- Current campaign state (`03`) in case the segment/cell is already live, paused, or blocked — don't draft copy for something that's explicitly on hold without saying so.

## Step 2 — Draft (generate mode only)

Write the sequence (default: 3 steps, Day 0 / Day 3 / Day 7, last step a soft close, unless the brief says otherwise). Follow the brand voice from the start — don't draft loosely and clean up later, since Gate 2 is mechanical and cheap to get right on the first pass.

## Step 3 — Run the QA gates

Check the draft (yours, or the pasted one in check mode) against every gate in `07-copy-generation-rules.md`:

1. Hard claims gate
2. Brand voice gate
3. Proof-point gate
4. Segment/persona/motion fit gate
5. Format gate
6. Persuasion & clarity gate

For any Gate 1–5 failure that's fixable by rewriting, fix it and re-check — silently, up to 3 passes. Don't show Patrick an intermediate draft or narrate the fixing; only the final result and the QA summary matter.

If a failure genuinely can't be resolved by rewriting (it depends on an unresolved call — Personio scope, FR/ES conflict, Enterprise motion mismatch, or the brief is asking for something the rules say shouldn't exist, like an Enterprise drip sequence), **stop revising it and surface it as a flag instead of guessing.** Don't silently drop the requirement and don't silently pick a side.

## Step 4 — Output

Give Patrick, in this order, nothing more:

1. **The copy** (or the corrected copy, in check mode) — clean, ready to paste into Instantly/Lemlist, no scaffolding.
2. **QA summary** — one compact table, gate → pass / fixed (say what changed) / flagged (say why it couldn't be auto-resolved):

   | Gate | Result |
   |---|---|
   | Hard claims | pass |
   | Brand voice | fixed — swapped "leverage" → "use" in step 2 |
   | Proof points | pass |
   | Segment/persona fit | pass |
   | Format | pass |

3. **Open flags**, only if any exist — one line each, referencing the specific `06-open-questions.md` flag. Omit this section entirely if there's nothing to flag; don't pad it.

Keep the summary short. The goal is Patrick can trust the copy from the table alone, without re-deriving why each line passed.

## Rules

- Never ship a Gate 1 failure. If you can't fix it and can't get sign-off in this conversation, don't produce the copy — explain what's blocking it instead.
- Don't invent proof points, benchmarks, or company names not in `07`'s approved list or explicitly supplied in the brief.
- Don't silently resolve one of the four open strategic flags — always surface it.
- If asked to check an existing draft that turns out fine, say so plainly — don't manufacture a "fixed" entry to look thorough.
- If the same brief comes back for another round (e.g. "make it punchier"), re-run all 5 gates again on the new draft — stylistic edits can reintroduce banned words or drift off brand voice just as easily as a first draft can.

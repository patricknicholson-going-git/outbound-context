---
name: context-refresh
description: "Weekly (or on-demand) reconciliation pass: runs sync-campaign-state, checks context/*.md for staleness against live tool state and Notion, drafts precise edits, flags judgment calls instead of resolving them, and commits on approval. Run this every Monday, or any time a session surfaces a fact that contradicts a file in here."
---

The failure mode this skill exists to prevent: stale context is worse than no context, because it produces confident but wrong output. `outbound-copy` and every other skill in this repo trusts `context/*.md` at face value — if those files are wrong, everything downstream is wrong. This skill is the only thing standing between "reconciled context" and "a second Notion tree that nobody trusts."

## Step 0 — Ground in live state

Run `sync-campaign-state` first (or reuse a snapshot from earlier the same session — don't re-pull if one already exists from today). You need `sync/campaign-state-snapshot.md` populated before you can tell what's actually stale.

## Step 1 — Find staleness signals

- Any "as of `DATE`" marker, or a "⚠️ fastest-moving" callout, in `context/*.md` where `DATE` is more than ~2 weeks old.
- Every drift flag in the sync snapshot (live campaign with no match in `03`, or vice versa).
- `notion-search` for the source pages each context file cites (the Outbound Sales Context tree, Campaign Reporting DB, Translations hub — URLs are in each file's header) — check for pages edited more recently than the context file's last "source" date.
- Anything in the current conversation or recent memory that plainly contradicts a file here (a pivot, a launched campaign, a killed angle) — don't wait for the next scheduled run to fix an obvious contradiction you already know about.

## Step 2 — Draft edits, file by file

For each affected file:

- **Factual update** (campaign status, a reply rate, a date, a "shelved → live" state change) — draft the edit directly.
- **Judgment call** (should a shelved angle come back, does a new campaign supersede an old cell's narrative, is a standing rule still right, does a strategic flag in `06-open-questions.md` need to close) — do **not** decide it yourself. Draft it as a flagged question instead, same as `outbound-copy` does for its own gates.

Don't rewrite a file's narrative wholesale because part of it is stale — edit only the parts that are actually wrong or missing. A refresh that reads like a full rewrite is harder to review than one that reads like a diff.

## Step 3 — Show the changelog, not the diff

Give Patrick one compact table, nothing else first:

| File | Change |
|---|---|
| `03-current-campaign-state.md` | updated — Mid Market now on V4 live, V1–V3 superseded |
| `06-open-questions.md` | flagged — new LinkedIn burnout campaign exists in Lemlist (paused) but isn't in any context file; is it live-track or shelved? |

If a file has no changes, don't list it. If nothing changed anywhere, say that plainly and stop — don't manufacture an update to look thorough.

## Step 4 — Apply and commit

On approval, make the edits, then:

```
git add -A
git commit -m "context-refresh <date>: <one-line scope>"
```

One commit per refresh run, not one per file — the point of git here is a reviewable trail of *when the repo caught up to reality*, not a granular file history.

## Rules

- Never silently resolve an open strategic flag (`06-open-questions.md`) or silently pick a side on a judgment call — always surface it, mirroring `outbound-copy`'s rule 3.
- Don't touch `sync/campaign-state-snapshot.md` directly — that's `sync-campaign-state`'s output, treat it as read-only input here.
- If asked to run this outside the weekly cadence (mid-session, because something just changed), scope the check to what's actually relevant instead of doing a full sweep — cheap and immediate beats comprehensive and slow when the trigger is a single known fact.

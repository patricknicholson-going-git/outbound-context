---
name: sync-campaign-state
description: "Pull live campaign status from Lemlist and Instantly via MCP and write a dated snapshot to sync/campaign-state-snapshot.md. Use standalone for a quick live-state check, or as Step 0 of context-refresh. Does not edit context/ files directly — that reconciliation is context-refresh's job."
---

You are pulling ground-truth campaign state from the tools, not from memory of what was last typed into `context/03-current-campaign-state.md`. The whole point of this skill is that campaign facts stop drifting between what's actually running and what the files claim.

## Step 1 — Lemlist

Call `mcp__lemlist__get_campaigns` with `search` scoped to the name families already known from `context/03-current-campaign-state.md` and `proposals/active-5-campaigns.md` (e.g. "Mid Market", "Upper Mid Market", "High Value Verticals", "Wave2"/"W2", "Evergreen", "LinkedIn", "Churn Winback"). Don't fetch unfiltered — there are 190+ campaigns in the workspace and an unscoped pull wastes context without adding signal.

For any campaign worth a number (running, or paused-but-referenced-in-context), call `mcp__lemlist__get_campaigns_stats` with its `campaignIds` for lifetime sent/reply metrics.

## Step 2 — Instantly

Call `mcp__instantly__list_campaigns` with a `search` term per name family — **never call it unfiltered**, the full workspace list runs into the hundreds of thousands of characters and will blow the context window for no benefit. Use `mcp__instantly__analytics_campaign_overview` (scoped by `id`/`ids` or `campaign_status`) for aggregate metrics on the ones that matter.

## Step 3 — Write the snapshot

Write `sync/campaign-state-snapshot.md`, overwriting any previous run:

```
# Campaign State Snapshot — pulled <date>

## Lemlist
| Campaign | Status | Sent | Replies | Reply rate |
|---|---|---|---|---|
...

## Instantly
| Campaign | Status | Sent | Replies | Reply rate |
|---|---|---|---|---|
...

## Drift flags
- Live campaigns with no match in context/03-current-campaign-state.md: [...]
- Campaigns named in context/03 with no live match found (renamed, archived, or search missed them): [...]
```

## Rules

- **Sent/reply/open counts from these tools are fine to trust.** Pipeline/meeting/opportunity counts are not — [`../../CLAUDE.md`](../../CLAUDE.md) rule 1 flags Instantly/Lemlist self-reported pipeline numbers as demonstrably unreliable. If a tool surfaces a meeting/opportunity count, note it as self-reported, don't state it as fact.
- This skill only writes `sync/campaign-state-snapshot.md`. It does not touch anything in `context/` — reconciling the snapshot against the narrative files is `context-refresh`'s job, since that requires judgment calls this skill shouldn't make silently.
- If a search term returns nothing, say so in the drift flags rather than assuming the campaign doesn't exist — naming may have shifted (e.g. "V1" campaigns have historically been superseded by "V2"/"V3"/"V4" of the same name family without the old context files being updated).

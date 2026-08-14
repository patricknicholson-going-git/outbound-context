# sync/

Machine-pulled snapshots, not hand-maintained context. `campaign-state-snapshot.md` is overwritten on every run of the `sync-campaign-state` skill (`.claude/skills/sync-campaign-state/SKILL.md`) — don't edit it by hand, it'll just get clobbered next run.

This exists so campaign status/metrics come from Lemlist and Instantly directly rather than being retyped from memory into `context/03-current-campaign-state.md`, which is how that file went stale for weeks at a time.

Reconciling a fresh snapshot against the narrative in `context/` is the `context-refresh` skill's job, not this one — sync only pulls and records, it doesn't judge what the drift means.

# Open work – fs-decisions

Open items for this repo. Done = tick the line in the same commit that does the work.

- [ ] 21.12. Decision kinds as objects behind one trait · Decision kinds (binding decision, poll with or without AI, admission, join, extend question to other groups, date finding) should be objects behind one trait (DecisionKind) instead of match chains; fs-decisions has no main yet
- [ ] 21.12. Detailed, freely combinable evaluation of decisions · Results can be grouped and combined by group or category, with very detailed evaluation
- [ ] 21.12. Group decisions per group · Each group decides for itself; a question can later be extended to other groups once a threshold is reached, and the threshold basis is still open (decision needed)
- [ ] 21.12. Karrot-style optional voting method · An optional, visible method per group, never a default: activity points within a period, counted as the number of the person's activities from the activities index, plus trust only as positive support that expires
- [ ] 21.12. Old organisation in the release callers · the decisions repo calls the old organisation's release workflow at a pinned version in its check and release workflows
- [ ] 21.12. Polls with AI participants · When switched on, an AI can join a poll and its votes form their own result category; closed circles and open polls follow ADR 0087 (architecture decision record 0087)
- [ ] 21.12. Stop objection instead of minus points · A "stop" objection with a reason pauses a choice; the group clarifies and dissolves the choice (model: Sociocracy 3.0 objection); no negative points
- [ ] 21.12. Terminfindung (date finding, Doodle-like) embedded in other programs · Date finding is one of the most important features; participation by link without an account, visibility (anonymous or public) set by the creator, tiered retention of results
- [ ] 21.12. Terminfindung visibility and retention settings · Creator sets anonymous or public at creation; results are kept fully, as result only, or not at all, chosen per period; the person who sets the end date confirms it and sends it as message or to-do
- [ ] 21.12. Decide whether the old decisions program is kept as a known build failure or only needs a pin fix before the new gate lands (main does not build: Tone and icon missing in simple decisions; the program will be replaced anyway) · proposed repo: fs-decisions (repo not in the list) (decision needed)
- [ ] 21.12. Own replacement cut for fs-decisions (RF-3) · After tag 0.0.16 the decisions program gets its own replacement cut; part of the old-patterns wave.

## Cards from the old central list (audit 23.12.2026; triage by the owner)

### Converting every program (blueprint and forms, no own code)
- [ ] Create a main branch for the decisions repo, which has none yet.

### Scaffold and blueprint (2)
- [ ] Decide: is the fs-decisions main build failure (missing `Tone` and `icon`) an old-stock exception or a pin fix, before the new gate lands?
- [ ] Create `main` with a first review YES and green CI in the repos that lack it (fs-decisions, fs-settings), and make it the default branch.
- [ ] Decide: accept the proposed cut that moves decisions and surveys logic out of `fs-forms-core` into modules `fs-module-survey` and `fs-module-decision`.

### Up front (8e, 02.12.)
- [ ] Set main as the default branch in fs-module-decision, fs-decisions and fs-server, whose pull requests currently target a branch without the trigger.

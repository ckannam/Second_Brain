# AutoResearch nightly queue — 2026-12-06 (Sunday weekly run)

Regenerated each run from `tasks/index.md` Open items (this file is an output, never an input).
Cadence gate: `TZ=America/New_York date +%u` → `7` (Sunday) → full loop runs.

## Phase 0 baseline

- **HEALTH_DEBT = 0** (orphans 0 × 3, missing_from_index 0 × 2, stale_claims 0 × 1).
- Pre-existing objective defect set: **empty**. Soft signals only (dangling wikilinks to
  `@local`/`@human` CRM pages + stub pages — unscored, not cloud-fixable).
- **Note:** 8 open PRs (#31–#38) from weekly runs since 2026-10-18 are queued for Cole's
  review and have not been merged. Latest merged night branch was `night-2026-10-11`.
  Pending PRs primarily contain DSIP/AFWERX Nov monitoring updates and concert-digest
  audit. Tonight's run avoids repeating those items to minimize conflict risk.

## Phase 1 fast-track heals (→ main, auto-merged)

**None.** HEALTH_DEBT is already 0 on `main`; no structural heal to fast-track tonight.

## Phase 2 build — Selected (@cloud, 2 items)

1. **🔁 @cloud DSIP + AFWERX December 2026 monitoring check** (first Wednesday of December
   was Dec 2, 2026 — now 4 days ago). The Nov 29 PR captured November state; this check
   covers whether any new human-performance FOTs or AFWERX Focused Open Topics opened for
   December, and whether the **One NC Matching FY2027 solicitation** (due Dec 14) has
   dropped early. Web-search DSIP, AFWERX, and SOCOM OSBP BAA for Dec 2026 updates.
   **Deliverable:** append a dated Dec 2026 monitoring note to
   `wiki/concepts/atp-federal-funding-landscape.md`. Progress note on task.

2. **@cloud Skill audit — `token-context-management` SKILL.md** (Improve + general skills).
   The `token-context-management` skill page has been referenced in progress notes but never
   received a dedicated audit page (see the "Remaining: Skill Creator A/B eval run" notes;
   audited skills so far: startup-radar, networking-prep, wiki-query, vault-autoresearch,
   skill-audits-2026 scoreboard). Different from `concert-digest` audit in pending PRs.
   Apply [[skill-authoring-playbook]] 6-section checklist; apply any structural fixes;
   create `wiki/concepts/skill-audit-token-context-management.md` audit record + update
   the running scoreboard.
   **Deliverable:** dedicated audit wiki page, any safe structural fixes to SKILL.md,
   indexed, reciprocally linked. Progress note on task.

## Phase 4 MODE B (planned)

- One generative enrichment proposal: based on Phase 2 findings. Target: new concept page
  or enrichment consolidating what's known about the Dec DSIP state and remaining ATP
  sourcing gaps — or a stub-fill for a high-value wiki page flagged as thin.

## Considered but skipped this run (with reason)

- **Skill audit — `concert-digest`** (@cloud): 4 pending PRs (#34, #35, #36, #37, #38)
  already contain this audit; repeating would create another conflict-prone version.
- **Train skills — Skill Creator A/B eval run** (@cloud): interactive eval run needs Cole.
- **Prompt max — eval-test 3 prompt-architect skills** (@cloud): interactive baseline needed.
- **Skill max — Skill Creator A/B eval run** (@cloud): interactive eval run needs Cole.
- **Build the source-seeking (MODE B) rung** (@cloud): wiring into `program.md` is Cole's call.
- **🔁 @cloud Read One NC Matching FY2027 solicitation** (@cloud): releases Dec 14, 2026 —
  not yet published (checked via web).
- **Tune HEALTH_DEBT weights** (@cloud): would touch frozen `score.py`. HEALTH_DEBT=0.
- **Try autoresearch loop hands-on** (@cloud): requires external GPU + spending. Ineligible.

## Not eligible this run (for reference — @local or @human)

All `@local` and `@human` items (xTech white paper, One NC claim, Fulbright deadlines &
materials, Neuro pipeline & accounts, CRM enrichment, finance decisions, Uship, Claude Corps
application steps, password holder, IG/YouTube exports, Solace/Atlanta Ventures follow-ups,
SOFWERX join, Barbara Knight email, Anthropic announcements ingest, etc.) are ineligible
for the cloud lane.

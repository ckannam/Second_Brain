# AutoResearch nightly queue — 2026-12-13 (Sunday weekly run)

Regenerated each run from `tasks/index.md` Open items (this file is an output, never an input).
Cadence gate: `TZ=America/New_York date +%u` → `7` (Sunday) → full loop runs.

## Phase 0 baseline

- **HEALTH_DEBT = 0** (orphans 0 × 3, missing_from_index 0 × 2, stale_claims 0 × 1).
- Pre-existing objective defect set: **empty**. Soft signals only (dangling wikilinks to
  `@local`/`@human` CRM/profile pages + stub pages — unscored, not cloud-fixable).

**Note on 2026-11-08 run:** That Sunday run completed Phase 0 + Phase 1 (no-op) but did not
create the night branch or PR — it appears to have ended after Phase 1. The build items
selected then (DSIP monitoring + concert-digest audit) are still open and are re-selected
tonight.

## Phase 1 fast-track heals (→ main, auto-merged)

**None.** HEALTH_DEBT is already 0 on `main`; no structural heal to fast-track tonight.

## Phase 2 build — Selected (@cloud, 2 items)

1. **🔁 @cloud DSIP + AFWERX Dec 2026 monitoring check** — The first Wednesday of December
   2026 was Dec 3; the Nov 8 run was skipped/incomplete; this check is overdue. The Oct 11
   note confirmed FY27 R1 runs Oct 28 – Nov 25, 2026 and has now closed. Scan for FY27
   Release 2 (expected Dec 2026 pre-release), new AFWERX Focused Open Topics (human
   performance), and SOCOM OSBP BAA updates via web search.
   **Deliverable:** add a dated Dec 2026 monitoring note to `wiki/concepts/atp-federal-funding-landscape.md`.
   Progress note on task.

2. **@cloud Skill audit — `concert-digest` SKILL.md** (Improve + general skills ongoing series).
   `concert-digest` (51 lines) is unaudited; no dedicated audit page exists. Apply the
   [[skill-authoring-playbook]] 6-section checklist; apply any structural no-behavior-change
   fixes; create `wiki/concepts/skill-audit-concert-digest.md`; update `skill-audits-2026.md`
   running scoreboard.
   **Deliverable:** dedicated audit wiki page, structural fixes if any, indexed, reciprocally
   linked. Progress note on task.

## Phase 4 MODE B (planned)

One generative enrichment proposal: either a new concept page filling a high-value dangling
link, or a source-seeking proposal, chosen after Phase 2 output.

## Considered but skipped this run (with reason)

- **Train skills — Skill Creator A/B eval run** (@cloud): interactive eval run needs Cole.
- **Prompt max — eval-test 3 prompt-architect skills** (@cloud): interactive baseline needed.
- **Skill max — Skill Creator A/B eval run** (@cloud): same interactive-eval blocker.
- **Build the source-seeking (MODE B) rung** (@cloud): wiring into `program.md` is Cole's call.
- **🔁 @cloud Read One NC Matching FY2027 solicitation** (@cloud): releases Dec 14, 2026 —
  not yet available (one day away).
- **Tune HEALTH_DEBT weights / add metrics** (@cloud): would touch frozen `score.py`. HEALTH_DEBT
  = 0 tonight — no urgency.
- **Try autoresearch loop hands-on** (@cloud): requires external GPU + spending. Ineligible.

## Not eligible this run (for reference — @local or @human)

All `@local` and `@human` items (xTech white paper, One NC claim, Fulbright deadlines,
Neuro pipeline, CRM enrichment, finance decisions, Uship, Claude Corps application steps,
password holder, IG/YouTube exports, outreach follow-ups, SOFWERX join, etc.) are ineligible
for the cloud lane.

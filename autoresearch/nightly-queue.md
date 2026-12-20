# AutoResearch nightly queue — 2026-12-20 (Sunday weekly run)

Regenerated each run from `tasks/index.md` Open items (this file is an output, never an input).
Cadence gate: `TZ=America/New_York date +%u` → `7` (Sunday) → full loop runs.

## Phase 0 baseline

- **HEALTH_DEBT = 0** (orphans 0 × 3, missing_from_index 0 × 2, stale_claims 0 × 1).
- Pre-existing objective defect set: **empty**. Soft signals only (dangling wikilinks to
  `@local`/`@human` CRM/profile pages + stub pages — unscored, not cloud-fixable).

**Carry-over note.** The 2026-12-13 Sunday run regenerated the queue and selected two build
items (DSIP monitoring + concert-digest audit) but — like the 2026-11-08 run — appears to have
ended after Phase 0/1 without creating a night branch or opening a PR. Both items are still open
and are re-selected tonight. Tonight's run forks the night branch and carries all build work to
one morning PR.

## Phase 1 fast-track heals (→ main, auto-merged)

**None.** HEALTH_DEBT is already 0 on `main`; no structural heal to fast-track tonight.

## Phase 2 build — Selected (@cloud, 3 items)

1. **🔁 @cloud DSIP + AFWERX Dec 2026 monitoring check** — The last monitoring note is dated
   2026-10-11 (FY27 Release 1). The first Wednesday of November (Nov 4) and of December (Dec 3)
   both passed uncovered because the Nov 8 and Dec 13 runs didn't complete. FY27 Release 1 closed
   Nov 25, 2026. Scan via web search for: FY27 Release 2 (first-Wednesday-of-December pre-release),
   any newly-opened AFWERX Focused Open Topic touching human performance, SOCOM OSBP BAA updates,
   and the unresolved ARM27BX01-DP001 topic flagged on Oct 11.
   **Deliverable:** add a dated Dec 2026 monitoring note to
   `wiki/concepts/atp-federal-funding-landscape.md`. Progress note on the task.

2. **🔁 @cloud Read the One NC Matching FY2027 solicitation** — The Dec 13 queue skipped this as
   "releases Dec 14, 2026 — one day away." It released **Dec 14**; today is **Dec 20**, so it is
   now available. Public solicitation read + summary — cloud-safe (no outward action, no decision;
   the filing itself remains `@human`). Web-verify the 50%-up-to-$75K match terms, eligibility
   window (executed Phase I before Jun 30, 2027), and portal.
   **Deliverable:** add a dated solicitation-read note to `wiki/concepts/atp-nc-nondilutive-funding.md`.
   Progress note on the task.

3. **@cloud Skill audit — `concert-digest` SKILL.md** (Improve + general skills ongoing series).
   `concert-digest` (51 lines) is unaudited; no dedicated audit page exists. Apply the
   [[skill-authoring-playbook]] 6-section checklist; apply any structural no-behavior-change
   fixes; create `wiki/concepts/skill-audit-concert-digest.md`; append a row to the
   [[skill-audits-2026]] running scoreboard.
   **Deliverable:** dedicated audit wiki page, structural fixes if any, indexed, reciprocally
   linked. Progress note on the task.

## Phase 4 MODE B (planned)

One generative enrichment proposal: chosen after Phase 2 output — likely a new concept/entity page
filling a high-value dangling link surfaced during the build, applying the new-page test + the
simplicity criterion (no thin filler).

## Considered but skipped this run (with reason)

- **Train skills / Prompt max / Skill max — Skill Creator A/B eval runs** (@cloud): each needs an
  interactive eval run with Cole; the cloud-doable audit increment of "Improve + general skills" is
  selected above (item 3).
- **Build the source-seeking (MODE B) rung** (@cloud): wiring into `program.md` is a loop-brain
  edit — Cole's call (`@human`); design already proposed, awaiting his review.
- **Tune HEALTH_DEBT weights / add metrics** (@cloud): would touch frozen `score.py`. HEALTH_DEBT
  = 0 tonight — no urgency.
- **Try autoresearch loop hands-on** (@cloud): requires an external GPU + spending. Ineligible.

## Not eligible this run (for reference — @local or @human)

All `@local` and `@human` items (xTech white paper, One NC *claim/filing*, SOFWERX seat, Fulbright
deadlines, Neuro pipeline, CRM enrichment, finance decisions, Uship, Claude Corps application
steps, password holder, IG/YouTube exports, outreach follow-ups, etc.) are ineligible for the
cloud lane.

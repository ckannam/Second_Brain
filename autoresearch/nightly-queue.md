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

**Concurrent-firing note (reconciled during Phase 5).** A second firing of this same nightly
task ran in parallel tonight (a Sonnet session) and pushed one squashed commit to this same night
branch: a lighter version covering the DSIP monitoring note + the One NC release-date conflict,
but it **skipped** the concert-digest audit and produced no MODE B page. On push rejection this
run **merged** that commit (no force-push, no rebase) and reconciled the overlap in favor of this
run's fuller, phase-structured work — folding in the two unique facts the other firing found
(the **FY27 Release 3** specifics and the **DAF27BX03-DV001** physiological-monitoring lead) and
keeping its new `@human` "verify DSIP R2/R3 topic lists" follow-up task. The duplicate monitoring
notes / progress lines it introduced were de-duplicated. One PR carries the combined result.

## Phase 1 fast-track heals (→ main, auto-merged)

**None.** HEALTH_DEBT is already 0 on `main`; no structural heal to fast-track tonight.

## Phase 2 build — Selected (@cloud, 3 items)

1. **🔁 @cloud DSIP + AFWERX Dec 2026 monitoring check** — last note was 2026-10-11; the Nov 4 +
   Dec 3 first-Wednesday windows went uncovered. Scan FY27 Release 2/3, AFWERX FOTs, SOCOM BAA,
   and the dangling ARM27BX01-DP001 topic.
   **Deliverable:** dated Dec 2026 monitoring note in `wiki/concepts/atp-federal-funding-landscape.md`.

2. **🔁 @cloud Read the One NC Matching FY2027 solicitation** — the Dec 13 queue skipped it as
   "one day away"; it released earlier than assumed (open since ~mid-Sept 2026). Public read +
   summary — cloud-safe (filing stays `@human`).
   **Deliverable:** dated read-note in `wiki/concepts/atp-nc-nondilutive-funding.md`.

3. **@cloud Skill audit — `concert-digest` SKILL.md** (Improve + general skills ongoing series).
   Last unaudited skill of its generation; apply the [[skill-authoring-playbook]] 6-section
   checklist + any structural fixes; create the audit page + scoreboard row.
   **Deliverable:** `wiki/concepts/skill-audit-concert-digest.md`, fixes, indexed, linked.

## Phase 4 MODE B (planned → built)

One generative enrichment proposal, chosen after Phase 2: **[[socom-potff-human-performance]]** —
a new concept page consolidating ATP's single most-direct DoD vehicle (SOCOM POTFF), scattered
until now across the federal landscape page, enriched with the Jan-2026 POTFF "proactive human
performance" reboot + HPDMS, the HWS-Division BAA mechanics, and the POTFF III prime-teaming route.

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

# AutoResearch nightly queue — 2026-11-29 (Sunday weekly run)

Regenerated each run from `tasks/index.md` Open items (this file is an output, never an input).
Cadence gate: `TZ=America/New_York date +%u` → `7` (Sunday) → full loop runs.

> **Note — two concurrent firings.** This date fired twice; the two runs did convergent work
> (same two build items, same SOCOM-BAA MODE B idea). The branch was reconciled into one clean
> set: a single SOCOM page ([[socom-baa-human-performance]]), one `concert-digest` audit, deduped
> index/scoreboard/task notes. This queue reflects the reconciled result.

## Phase 0 baseline

- **HEALTH_DEBT = 0** (orphans 0 × 3, missing_from_index 0 × 2, stale_claims 0 × 1).
- Pre-existing objective defect set: **empty**. Soft signals only (dangling wikilinks to
  `@local`/`@human` CRM/stub pages — unscored, not cloud-fixable).
- Continuity note: the 2026-11-08 run generated its queue and did the Phase-1 no-op but never
  forked a build branch, so its two planned items (DSIP/AFWERX Nov check + concert-digest audit)
  were never executed — re-selected and completed tonight.

## Phase 1 fast-track heals (→ main, auto-merged)

**None.** HEALTH_DEBT is already 0 on `main`; no structural heal to fast-track tonight.

## Phase 2 build — Selected (@cloud, 2 items) — DONE

1. **🔁 @cloud DSIP + AFWERX monitoring check — Nov 2026** (the recurring first-Wednesday
   monitor; the missed Nov 4 check). **FY27 Release 2 is LIVE** — pre-released Nov 4, opens DSIP
   **Dec 2, 2026**, closes Jan 6, 2027; 83 topics (33 D2P2-only); **topic-author contact window
   open now through Dec 2** (the actionable item). **No direct human-performance topic** (two weak
   adjacencies: DTR27BZ02-NV004 blast-injury, MDA27BZ02-DV009 operator models). **ARM27BX01-DP001
   resolved** (Army spectrum/EW, not HP — Oct-11 flag closed). **SOCOM BAA pinned**:
   HT9425-23-S-SOC1, eBRAP the authoritative path (correcting the unverified discovery@socom.mil).
   → dated note in [[atp-federal-funding-landscape]]; progress note on task.

2. **@cloud Skill audit — `concert-digest` SKILL.md** (Improve + general skills). Applied the
   [[skill-authoring-playbook]] 6-section checklist: 5/6 clean; **§1 structural fix** (description
   "Use to compose" → third-person "Composes…", every trigger preserved, no-behavior-change, same
   class as the startup-radar fix); §5 evals recommended (flagged higher priority — the skill
   performs an outward iMessage send). → new [[skill-audit-concert-digest]]; [[skill-audits-2026]]
   scoreboard updated; indexed; progress note on task.

## Phase 4 MODE B — DONE

**New concept page [[socom-baa-human-performance]]** — the USSOCOM Extramural Biomedical & Human
Performance R&D BAA (HT9425-23-S-SOC1), ATP's highest mission-fit standing federal vehicle
(names "human performance optimization"; rolling via eBRAP; runs to Jul 2028; independent of the
DSIP cycle). No dedicated page existed; passes the new-page test (a distinct, reusable funding
vehicle vs. the strategic overview page). Indexed; reciprocal link from
[[atp-federal-funding-landscape]]. Review lane (new factual prose).

## Considered but skipped this run (with reason)

- **Train skills / Prompt max / Skill max — Skill Creator A/B eval run** (@cloud): interactive
  eval run needs Cole at the keyboard. Not cloud-doable unattended.
- **Build the source-seeking (MODE B) rung** (@cloud): design proposed 2026-09-13/09-27; wiring
  into `program.md` is a loop-brain edit = Cole's call (@human-gated).
- **🔁 @cloud Read One NC Matching FY2027 solicitation**: releases **Dec 14, 2026** — not yet
  available.
- **Tune HEALTH_DEBT weights / add metrics** (@cloud): would touch the **frozen** `score.py` —
  forbidden. Also HEALTH_DEBT = 0 tonight.
- **Try autoresearch loop hands-on** (@cloud): requires external GPU rental + spending —
  outward/irreversible, ineligible.

## Not eligible this run (for reference — @local or @human)

All `@local` and `@human` items (xTech white paper, One NC claim, eligibility unknowns, Duke
I&E / NC-COMP / SBTDC, NSF/NC IDEA submissions, Fulbright deadlines & materials, Neuro pipeline
& accounts, CRM enrichment, finance decisions, Uship, Claude Corps application steps, password
holder, IG/YouTube exports, Solace/Atlanta Ventures follow-ups, SOFWERX join, Barbara Knight
email, etc.) are ineligible for the cloud lane and were not attempted.

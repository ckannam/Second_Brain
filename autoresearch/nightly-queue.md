# AutoResearch nightly queue — 2026-11-29 (Sunday weekly run)

Regenerated each run from `tasks/index.md` Open items (this file is an output, never an input).
Cadence gate: `TZ=America/New_York date +%u` → `7` (Sunday) → full loop runs.

## Phase 0 baseline

- **HEALTH_DEBT = 0** (orphans 0 × 3, missing_from_index 0 × 2, stale_claims 0 × 1).
- Pre-existing objective defect set: **empty**. Soft signals only (dangling wikilinks to
  `@local`/`@human` CRM/stub pages — unscored, not cloud-fixable).
- Continuity note: the 2026-11-08 run generated its queue and did the Phase-1 no-op but never
  forked a build branch, so its two planned items (DSIP/AFWERX Nov check + concert-digest audit)
  were never executed. They are re-selected tonight — both still genuinely pending.

## Phase 1 fast-track heals (→ main, auto-merged)

**None.** HEALTH_DEBT is already 0 on `main`; no structural heal to fast-track tonight.

## Phase 2 build — Selected (@cloud, 2 items)

1. **🔁 @cloud DSIP + AFWERX monitoring check — Nov 2026** (the recurring first-Wednesday
   monitor). Last run 2026-10-11; the Nov 4 first-Wednesday check was missed, and FY27 R1
   closed Nov 25, 2026 — so a fresh sweep is overdue and timely. Web-search DSIP/AFWERX/SOCOM
   channels for new human-performance Focused Open Topics, FY27 Release 2 pre-release signals,
   and SOCOM OSBP BAA updates.
   **Deliverable:** add a dated Nov 2026 monitoring note to
   `wiki/concepts/atp-federal-funding-landscape.md` with web-verified findings (secondary
   sources flagged; DSIP site historically proxy-blocked). Progress note on the task. Review lane.

2. **@cloud Skill audit — `concert-digest` SKILL.md** (Improve + general skills). One of the
   remaining unaudited vault skills (no dedicated audit page; others still unaudited:
   `token-context-management`, the 3 prompt skills). Apply the [[skill-authoring-playbook]]
   6-section checklist; apply any structural, no-behavior-change fixes only.
   **Deliverable:** new `wiki/concepts/skill-audit-concert-digest.md` audit record, any safe
   structural SKILL.md fixes, update to the [[skill-audits-2026]] running scoreboard, indexed +
   reciprocally linked. Progress note on the task. Review lane.

## Phase 4 MODE B (planned)

- One generative enrichment proposal chosen after Phase 2 — likely a stub-fill or a new concept
  page warranted by the build research (candidate: a page the DSIP sweep or audit surfaces as a
  genuine gap, applying AGENTS.md's new-page test + simplicity criterion). No thin filler.

## Considered but skipped this run (with reason)

- **Train skills / Prompt max / Skill max — Skill Creator A/B eval run** (@cloud): interactive
  eval run needs Cole at the keyboard. Not cloud-doable unattended.
- **Build the source-seeking (MODE B) rung** (@cloud): design proposed 2026-09-13/09-27; wiring
  into `program.md` is a loop-brain edit = Cole's call (@human-gated). No new cloud deliverable.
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

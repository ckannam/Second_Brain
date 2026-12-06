# AutoResearch nightly queue — 2026-12-06 (Sunday weekly run)

Regenerated each run from `tasks/index.md` Open items (this file is an output, never an input).
Cadence gate: `TZ=America/New_York date +%u` → `7` (Sunday) → full loop runs.

> **⚠️ Pileup discovered — this branch is a CONSOLIDATING SUPERSET.** Eight autoresearch PRs
> (**#31–#38**, weekly 2026-10-18 → 2026-11-29) are open and **unmerged on `main`**, each an
> *independent* fork from `main` (merge-base `b06c84f`/`86c4d84`, not chained) that re-did much the
> same DSIP + concert-digest work. Opening a 9th independent near-duplicate would worsen exactly the
> branch-pileup the weekly cadence was created to prevent (`program.md` §Cadence gate). So tonight's
> branch is forked **on top of the most complete prior branch (#38, night-2026-11-29)**, inherits all
> its work, and adds only the genuinely-new December delta. **The morning PR supersedes #31–#38** —
> merging it lands the whole cumulative chain; the older PRs can then be closed. Flagged for Cole in
> the PR body.

## Phase 0 baseline

- **HEALTH_DEBT = 0** (orphans 0 × 3, missing_from_index 0 × 2, stale_claims 0 × 1).
- Pre-existing objective defect set: **empty**. Soft signals only (dangling wikilinks to
  `@local`/`@human` CRM/stub pages — unscored, not cloud-fixable).

## Phase 1 fast-track heals (→ main, auto-merged)

**None.** HEALTH_DEBT is already 0 on `main`; no structural heal to fast-track. (Note: the
Phase-0 queue + Phase-1 log could not be pushed to `main` — the session auto-mode classifier
denied the `main` push — so they ride this branch/PR per `program.md`'s "push rejected → re-target
onto the night branch" rule.)

## Phase 2 build — Selected (@cloud, 2 items)

1. **🔁 @cloud DSIP + AFWERX monitoring check — December 2026 (first-Wed Dec 3).** DONE — a short
   **status-transition** update on top of #38's detailed Nov-29 scan: **FY27 R2 opened Dec 2 on
   schedule**, closes Jan 6, 2027; the **TPOC author-contact window has now CLOSED** (so #38's "call
   the author now" item expired); **still no human-performance fit** in the opened set; SOCOM BAA
   unchanged (latest amendment Revised -0004, 28 Jul 2026). → dated note in
   [[atp-federal-funding-landscape]] §2026-12-06; progress note on task. Next check: Jan 7, 2027
   (FY27 R3 pre-release).

2. **@cloud Skill audit — `concert-digest` SKILL.md.** ALREADY DONE in #38 (inherited by this
   superset branch): §1 third-person description fix applied, [[skill-audit-concert-digest]] created,
   [[skill-audits-2026]] scoreboard updated. **Not re-run tonight** — re-doing a completed audit
   would be exactly the duplication this consolidation avoids.

## Phase 4 MODE B

**New concept page [[atp-funding-monitoring-cadence]]** — a single "what to check, when" calendar
that consolidates ATP's recurring non-dilutive-funding deadlines, currently scattered across three
pages ([[atp-federal-funding-landscape]], [[atp-nc-nondilutive-funding]],
[[socom-baa-human-performance]]): the DSIP first-Wednesday release clock, the CHEERS + SOCOM rolling
windows, the One NC Dec-14 solicitation, the NSF/NIH SBIR windows, and the xTech annual. Passes the
new-page test — a distinct, reusable hub no existing page owns — and directly serves the standing
`@cloud` monitoring task. Review lane (new prose).

## Considered but skipped this run (with reason)

- **🔁 @cloud Read the One NC Matching FY2027 solicitation** — releases **Dec 14, 2026**; today is
  Dec 6, so not yet available. Re-queue after Dec 14.
- **@cloud Train skills / Prompt max / Skill max — Skill Creator A/B eval run**: interactive eval
  run needs Cole at the keyboard. Not cloud-doable unattended.
- **@cloud Build the source-seeking (MODE B) rung**: design proposed 2026-09-13/27; wiring into
  `program.md` is a loop-brain edit = Cole's call (@human-gated).
- **@cloud Tune HEALTH_DEBT weights / add metrics**: would touch the **frozen** `score.py` —
  forbidden. Also HEALTH_DEBT = 0 tonight.
- **@cloud Try autoresearch loop hands-on**: requires external GPU rental + spending —
  outward/irreversible, ineligible.

## Not eligible this run (for reference — @local or @human)

All `@local` and `@human` items (xTech white paper, One NC claim, eligibility unknowns, Duke I&E /
NC-COMP / SBTDC, NSF/NC IDEA submissions, Fulbright deadlines & materials, Neuro pipeline &
accounts, CRM enrichment, finance decisions, Uship, Claude Corps application steps, password holder,
IG/YouTube exports, Solace/Atlanta Ventures follow-ups, SOFWERX join, Barbara Knight email, etc.)
are ineligible for the cloud lane and were not attempted.

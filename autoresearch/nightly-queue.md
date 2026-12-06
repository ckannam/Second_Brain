# AutoResearch nightly queue — 2026-12-06 (Sunday weekly run)

Regenerated each run from `tasks/index.md` Open items (this file is an output, never an input).
Cadence gate: `TZ=America/New_York date +%u` → `7` (Sunday) → full loop runs.

> **⚠️ Two things happened tonight — both handled on this one branch.**
>
> **(1) PR pileup → this branch is a CONSOLIDATING SUPERSET.** Eight autoresearch PRs (**#31–#38**,
> weekly 2026-10-18 → 2026-11-29) are open and **unmerged on `main`**, each an *independent* fork
> re-doing similar DSIP + concert-digest work. Rather than open a 9th duplicate (worsening exactly
> the pileup the weekly cadence was created to prevent), tonight's branch is forked **on top of #38**
> (the most complete) and inherits all its work. **The morning PR supersedes #31–#38** — merging it
> lands the whole cumulative chain; the older PRs can then be closed.
>
> **(2) This date fired twice (concurrent firings), like 2026-11-29.** The other firing produced a
> separate `night-2026-12-06` on origin (based on `main`, not #38) that audited a *different* skill
> (`token-context-management`) and created a *different* MODE B page (`xtech-search`). The two were
> reconciled into this one branch via `git merge` (union merge drivers + hand-resolved the two real
> conflicts), keeping both firings' distinct deliverables and the more accurate text where they
> overlapped (SOCOM BAA = Revised-0004/eBRAP, not the other firing's Revised-0003/discovery@socom.mil).

## Phase 0 baseline

- **HEALTH_DEBT = 0** (orphans 0 × 3, missing_from_index 0 × 2, stale_claims 0 × 1).
- Pre-existing objective defect set: **empty**. Soft signals only (dangling wikilinks to
  `@local`/`@human` CRM/stub pages — unscored, not cloud-fixable).

## Phase 1 fast-track heals (→ main, auto-merged)

**None.** HEALTH_DEBT is already 0 on `main`. (Phase 0/1 could not push to `main` — the session
auto-mode classifier denied the `main` push — so they ride this branch/PR per `program.md`'s
"push rejected → re-target onto the night branch" rule.)

## Phase 2 build — DONE (reconciled union of both firings)

1. **🔁 @cloud DSIP + AFWERX monitoring check — December 2026.** Status-transition update on top of
   #38's detailed Nov-29 scan: **FY27 R2 opened Dec 2 on schedule**, closes Jan 5/6 2027; the TPOC
   author-contact window has now **closed**; **still no human-performance fit**; SOCOM BAA unchanged
   (Revised -0004, 28 Jul 2026). Folded in the other firing's useful One-NC release-date precedent
   (FY2026 Dec 15 2025 / FY2025 Oct 18 2024). → [[atp-federal-funding-landscape]] §2026-12-06.

2. **@cloud Skill audits (Improve + general skills) — two this cycle.**
   - **`concert-digest`** — inherited complete from #38 (§1 third-person fix;
     [[skill-audit-concert-digest]]). Not re-run.
   - **`token-context-management`** — from the concurrent firing: §1/§2/§4 clean, §3/§6 aging-constant
     risk flagged, §5 evals recommended, 0 structural fixes. [[skill-audit-token-context-management]].
   - Both rows merged into the [[skill-audits-2026]] scoreboard.

## Phase 4 MODE B — DONE (two generative pages, one per firing, both kept)

- **[[atp-funding-monitoring-cadence]]** (this firing) — a "what to check, when" scheduling overlay
  consolidating the recurring first-Wednesday DSIP clock + rolling SOCOM/CHEERS/ARL windows + the
  dated windows scattered across the three ATP funding lane pages. New-page test: a distinct,
  reusable hub no existing page owned.
- **[[xtech-search]]** (concurrent firing) — filled the previously-indexed-but-missing xTech|Search
  entity page (Army Applications Lab prize competition; ATP eligibility + framing). Legitimate
  stub-fill of a page many others already linked.

## Considered but skipped this run (with reason)

- **🔁 @cloud Read the One NC Matching FY2027 solicitation** — releases **Dec 14, 2026**; today is
  Dec 6, so not yet available. Re-queue after Dec 14. (Release-date precedent captured in the Dec-6
  monitoring note.)
- **@cloud Train skills / Prompt max / Skill max — Skill Creator A/B eval run**: interactive eval
  run needs Cole at the keyboard. Not cloud-doable unattended.
- **@cloud Build the source-seeking (MODE B) rung**: wiring into `program.md` is a loop-brain edit =
  Cole's call (@human-gated).
- **@cloud Tune HEALTH_DEBT weights / add metrics**: would touch the **frozen** `score.py`. Also
  HEALTH_DEBT = 0 tonight.
- **@cloud Try autoresearch loop hands-on**: requires external GPU rental + spending — ineligible.

## Not eligible this run (for reference — @local or @human)

All `@local` and `@human` items (xTech white paper, One NC claim, eligibility unknowns, Duke I&E /
NC-COMP / SBTDC, NSF/NC IDEA submissions, Fulbright deadlines & materials, Neuro pipeline &
accounts, CRM enrichment, finance decisions, Uship, Claude Corps application steps, password holder,
IG/YouTube exports, Solace/Atlanta Ventures follow-ups, SOFWERX join, Barbara Knight email, etc.)
are ineligible for the cloud lane and were not attempted.

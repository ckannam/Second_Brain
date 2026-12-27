# AutoResearch nightly queue — 2026-12-27 (Sunday weekly run)

Regenerated each run from `tasks/index.md` Open items (this file is an output, never an input).
Cadence gate: `TZ=America/New_York date +%u` → `7` (Sunday) → full loop runs.

## ⚠️ Concurrency + backlog note (read first)

Two firings of this exact Sunday task ran minutes apart. The **first** (Sonnet) completed
Phase 0/1 + the Dec DSIP monitoring note and opened **PR #42** (`autoresearch/night-2026-12-27`),
but skipped the concert-digest audit and the MODE B proposal and left One NC only partly done.
This (second) run **continues on the same branch** to finish those phases — **no duplicate PR**.

**Backlog:** PRs **#31–#42 are all open and unmerged** against `main`. The morning-PR review lane
is backing up; the loop keeps producing weekly PRs that aren't being merged. Flagged for Cole.

## Phase 0 baseline

- **HEALTH_DEBT = 0** (orphans 0 × 3, missing_from_index 0 × 2, stale_claims 0 × 1).
- Pre-existing objective defect set: **empty**. Soft signals only (dangling wikilinks to
  `@local`/`@human` CRM/profile pages + stub pages — unscored, not cloud-fixable).

## Phase 1 fast-track heals (→ main, auto-merged)

**None.** HEALTH_DEBT is already 0 on `main`; no structural heal to fast-track.

## Phase 2 build — this run (branch, 3 items)

1. **🔁 @cloud DSIP + AFWERX Dec 2026 monitoring check** — *done by the first firing* (note on
   [[atp-federal-funding-landscape]]): FY27 R2 pre-released Nov 4, opened Dec 2, proposals due
   **Jan 6 2027**; no human-performance / 711 HPW topic confirmed (secondary sources; DSIP
   unreachable from the sandbox); SOCOM standing BAA remains the most direct fit. Task stays open
   (recurring); next check Jan 6.

2. **🔁 @cloud One NC Matching FY2027 solicitation** — *advanced, still open.* Confirmed the
   FY2027 solicitation **released Dec 14, 2026** and is now live, but `commerce.nc.gov` is outside
   this session's allowed network domains so the primary text is unreadable from the cloud. Logged
   the one unresolved figure — the Phase I cap (**$75K vs $60K** across secondary guides) — plus
   the exact unblock path, on [[atp-nc-nondilutive-funding]]. Needs a network allow or a
   @local/@human fetch to finish.

3. **@cloud Skill audit — `concert-digest`** (Improve + general skills series) — *done.* First
   dedicated per-section audit → [[skill-audit-concert-digest]]; §1 description fixed
   second→third-person (no-behavior-change form fix applied to the SKILL.md); §2–§4/§6 clean; §5
   three eval tests recommended for Cole. [[skill-audits-2026]] scoreboard now tracks 5 skills.

## Phase 4 MODE B (done)

Enriched the well-linked `json-prompting` stub (5 lines → full concept page): why structuring a
prompt as JSON buys control/consistency, where it pays off (image gen + exact text-in-image,
structured extraction, repeatable pipelines), the honest limits (still a text prompt; prefer
native structured outputs / a DSL when guarantees matter), and its place in the
"constrain-the-representation" family alongside [[agentic-dsl]]. Reciprocal link added; HEALTH_DEBT
unchanged (0).

## Considered but skipped this run (with reason)

- **Train / Prompt max / Skill max — Skill Creator A/B eval runs** (@cloud): interactive, need Cole.
- **Build the source-seeking (MODE B) rung** (@cloud): wiring into `program.md` is Cole's call.
- **Tune HEALTH_DEBT weights / add metrics** (@cloud): would touch frozen `score.py`; debt = 0.
- **Try autoresearch loop hands-on** (@cloud): external GPU + spending. Ineligible.
- **Sourcing & verification — Code with Claude 2026** (@human): tagged @human (verify vs primary).

## Not eligible this run (for reference — @local or @human)

All `@local` / `@human` items (xTech white paper, One NC Incentive claim, Fulbright deadlines,
Neuro pipeline, CRM enrichment, finance decisions, Uship, Claude Corps steps, password holder,
IG/YouTube exports, outreach follow-ups, SOFWERX join, etc.) are ineligible for the cloud lane.

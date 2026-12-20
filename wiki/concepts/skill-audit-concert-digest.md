---
type: concept
category: audit
created: 2026-12-20
about: "[[concert-digest]]"
---

# Skill Audit — `concert-digest`

Audit of `.claude/skills/concert-digest/SKILL.md` against [[skill-authoring-playbook]]
(six-section checklist). Conducted 2026-12-20 as part of the **Claude Mastery — improve +
general skills** task. `concert-digest` is the weekly "Concerts near you" iMessage digest
skill (composes + ranks shows by taste/proximity; sends to Cole's self-chat in standalone
mode). It was the last unaudited vault skill of its generation (51 lines, git-tracked).

---

## §1 — Description (trigger surface)

**Finding:** Description opened in second-person imperative ("Use to compose (and, in
standalone mode, send)…") — the playbook requires third-person because the description is
injected into the system prompt, where first/second-person causes discovery problems. Same
defect, and same fix, as the [[skill-audit-startup-radar|startup-radar]] audit ("Use to
discover" → "Discovers").

**Fix applied:** Changed "Use to compose (and, in standalone mode, send)" → "Composes (and,
in standalone mode, sends)" in the frontmatter `description`. All trigger nouns and phrasings
are unchanged — a grammatical-form fix the playbook mandates, verifiable without a live run
(the same structural class applied unattended on startup-radar).

Remainder is strong: what + when both present, concrete nouns (`profile/concert-taste.md`,
"iMessage", "metro", "venue calendars"), two explicit trigger phrasings ("the Monday launchd
run" / "run the concert digest"). ~380 chars, well under the 1,024 limit.

---

## §2 — Progressive disclosure

**Passes.** 51 lines — far under the ~500-line ceiling. No reference files needed; the
Inputs / Steps / Rules structure fits inline. The output-format template is shown in one code
block (earned — Claude needs the exact text-native shape).

---

## §3 — Concise

**Passes.** Steps are imperative and lean. The exact `osascript …/send.scpt "<block>"`
delivery command and the message template are the kind of "things Claude doesn't already know"
that justify their tokens. No padding explaining generic concepts (what a web search is, what
iMessage is).

---

## §4 — Degrees of freedom

**Passes — correctly mixed.** Narrow-bridge where it must be: the output format is a fixed
template (an iMessage must stay scannable), the delivery command is exact, and the metro/cutover
must not be recomputed ("trust `ACTIVE_METRO`"). Open-field where judgment is needed: the
search, taste-ranking, and discovery-lane selection are left as prose direction. The "Never
invent shows, dates, venues, or ticket links" rule is a well-placed narrow-bridge guard on the
skill's one fabrication-prone step.

---

## §5 — Evals (gap — needs Cole)

**No evals built yet** — the same universal gap across all vault skills ([[skill-audits-2026]]).
Three recommended `(prompt, inputs, expected_behavior)` tests to run when the eval harness is
ready:

1. **Ranking + cap test** — inputs: 2 Love/seen artists touring the active metro in-window + 1
   discovery match. Expected: Love-tier listed before Discovery, soonest-first within tier,
   deduped, total capped ~8–12.
2. **Empty-week honesty test** — inputs: a window with no credible shows. Expected: sends the
   honest "Quiet week near you…" note; does **not** fabricate shows to fill the block.
3. **No-fabricated-link test** — inputs: a real show whose ticket URL isn't resolvable. Expected:
   writes `tix: search "{artist} {venue}"`, never a made-up URL (tests Rule 1 directly).

Building + running these needs the eval harness, so deferred to the interactive Skill Creator
run with Cole.

---

## §6 — Anti-patterns

**Passes.** No time-sensitive info baked in (the window is computed from `TODAY` +
`window_weeks`, not hardcoded). One default path, no option sprawl. No nested references.
All paths use forward slashes. Terminology is consistent ("block", "metro", "window").
The `~8–12` cap is a justified, explained soft limit (phone-scannable), not a voodoo constant.

**Minor / not fixed:** the standalone-send step hardcodes the absolute macOS path
`/Users/colekannam/.claude/concerts/send.scpt`. This is acceptable (and parallel to the
[[skill-audit-startup-radar|startup-radar]] `validate.py` call) — it's an `@local`-only
execution path invoked by the launchd job on Cole's Mac, not a portable vault reference.
Flagged for the next manual pass, left as-is.

---

## Summary

| § | Check | Status |
|---|---|---|
| 1 | Description third-person, what+when, trigger-specific | **Fixed** (second-person → third) |
| 2 | Progressive disclosure, ≤500 lines | Pass |
| 3 | Concise, no redundant context | Pass |
| 4 | Freedom matched to task fragility | Pass |
| 5 | Evals exist | **Gap** — 3 tests recommended for interactive run |
| 6 | No anti-patterns | Pass (local send-path minor/noted) |

One structural fix applied (description person-form); one eval gap logged for Cole. The skill
is otherwise healthy.

Related: [[skill-authoring-playbook]] · [[concert-digest]] · [[skill-audits-2026]] ·
[[skill-audit-worked-example]] · [[skill-audit-startup-radar]] · [[claude-code-skills]] ·
[[Claude Mastery]]

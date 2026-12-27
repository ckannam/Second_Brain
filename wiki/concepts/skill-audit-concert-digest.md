---
type: concept
category: audit
created: 2026-12-27
about: "[[concert-digest]]"
---

# Skill Audit — `concert-digest`

Audit of `.claude/skills/concert-digest/SKILL.md` against [[skill-authoring-playbook]]
(six-section checklist). Conducted 2026-12-27 as part of the **Claude Mastery — improve +
general skills** task. The 2026-08-08 vault-wide sweep in [[skill-audit-worked-example]] gave
`concert-digest` a one-line pass (§1 ✅, path ✅, clean); this is the first dedicated per-section
audit.

---

## §1 — Description (trigger surface)

**Finding:** The `description` opened in the second-person imperative ("Use to compose (and, in
standalone mode, send)…"). The playbook requires **third person** ("Composes…"): the description
is injected into the system prompt, where first/second-person phrasing degrades retrieval — the
same defect fixed on `startup-radar` and flagged on `wiki-query`.

**Fix applied (structural, no behavior change):** "Use to compose (and, in standalone mode,
send)" → "Composes (and, in standalone mode, sends)". Every trigger phrase is unchanged ("run
the concert digest", "Concerts near you", "weekly … iMessage digest", the Monday-launchd hook),
so *when* the skill fires is identical — only grammatical person changes.

Remainder of the description is strong: names the inputs it reads (`profile/concert-taste.md`),
the two trigger paths (Monday launchd run / "run the concert digest"), and the deliverable (a
text-native iMessage block). Well within the length limit.

---

## §2 — Progressive disclosure

**Passes.** Body is 51 lines (ceiling ~500). Inputs, a 6-step procedure, and a Rules block fit
inline; no nested reference file is warranted at this size. The compose-block template is shown
once as a fenced example rather than described — correct.

---

## §3 — Concise

**Passes.** Steps are imperative and lean; the output format lives in a code block (near-zero
explanatory overhead) and the skill correctly assumes Claude knows what iMessage / a venue
calendar is. The "Never invent shows/dates/venues/links" rule reads like it overlaps AGENTS.md's
"never invent facts", but it is **earned**: it is operation-specific (shows, dates, ticket links)
and carries a concrete fallback instruction (`tix: search "{artist} {venue}"` instead of a
fabricated URL) that AGENTS.md does not provide. Keep it.

---

## §4 — Degrees of freedom

**Passes.** Freedom is matched to the task. Narrow-bridge where correctness is fragile: the exact
output block format, the delivery contract (`osascript …/send.scpt` for `standalone`; return-only
for `section`, "do not also print a duplicate"), the ranking order (taste tier → soonest date),
the ~8–12 cap, and dedup. Prose latitude where judgment is needed: picking discovery artists that
match the seed lanes. The "trust `ACTIVE_METRO`, do not recompute" guard is a good narrow-bridge
rail against a known failure mode.

---

## §5 — Evals (gap — needs Cole)

**No evals built yet** — the universal §5 gap across all vault skills (see [[skill-evals-playbook]],
[[skill-audits-2026]]). Three recommended `(input, fixture, expected_behavior)` tests to run once
an eval harness exists:

1. **Ranking test** — fixture with one *love*, one *want-to-see*, and one *discovery* show all
   in-window → expect ordering love > want-to-see > discovery, then soonest date within tier.
2. **Empty-week honesty test** — fixture where search returns nothing credible → expect the honest
   "🎵 Quiet week near you…" fallback, **not** invented shows or fabricated ticket links.
3. **Mode-contract test** — `MODE=section` → returns ONLY the block and does **not** invoke the
   `osascript` send; `MODE=standalone` → sends via the script then stops without a duplicate print.

---

## §6 — Anti-patterns

**Clean.** The absolute path `osascript /Users/colekannam/.claude/concerts/send.scpt` is **correct**
— it targets an external system script on Cole's Mac (not a vault-internal file), the same exemption
[[skill-audit-worked-example]] already recorded for this skill. No time-sensitive data is baked in
(`TODAY` and `ACTIVE_METRO` are passed at launch; `window_weeks` is read from the profile). No voodoo
constants (the ~8–12 cap is a soft readability guide). Terminology is consistent (metro / window /
block). No `utils`/`helper` naming.

---

## Summary

| § | Check | Status |
|---|---|---|
| 1 | Description third-person, what+when, trigger-specific | **Fixed** (second-person → third) |
| 2 | Progressive disclosure, ≤500 lines | Pass |
| 3 | Concise, no redundant context | Pass |
| 4 | Freedom matched to task fragility | Pass |
| 5 | Evals exist | **Gap** — 3 tests recommended for interactive run |
| 6 | No anti-patterns | Pass (absolute `osascript` path correct — external script) |

One structural fix applied (§1 third-person); one eval gap logged for Cole. Skill is otherwise
healthy.

Related: [[skill-authoring-playbook]] · [[concert-digest]] · [[skill-audits-2026]] ·
[[skill-audit-worked-example]] · [[skill-evals-playbook]] · [[skill-audit-startup-radar]] ·
[[Claude Mastery]]

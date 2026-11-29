---
type: concept
created: 2026-11-29
---

# Skill audit — `concert-digest`

Applies the [[skill-authoring-playbook]] 6-section checklist to the `concert-digest` vault
skill. Companion to the running [[skill-audits-2026]] log and the [[skill-audit-worked-example]]
template. Part of the **Improve + general skills** sweep ([[Claude Mastery]]) — `concert-digest`
was one of the remaining unaudited vault skills (others still open: `token-context-management`,
the three prompt-architect skills).

**Subject:** `.claude/skills/concert-digest/SKILL.md`, 51 lines, git-tracked. Composes Cole's
weekly "Concerts near you" iMessage digest: reads `profile/concert-taste.md`, takes
`ACTIVE_METRO` / `TODAY` / `MODE` from the launch prompt, web-searches his love/want-to-see
artists + the metro's venue calendars, adds taste-matched discovery, ranks and caps at ~8–12
shows, and delivers a text-native block (standalone mode sends via `osascript`, section mode
returns the block only). Triggered by the Monday launchd run or "run the concert digest."

One safety rule for this series (per [[skill-audits-2026]]): **only structural / no-behavior-change
fixes** are applied unattended; trigger-surface *content* and body changes are recommendations
for Cole. The §1 fix below is the no-behavior-change kind — a grammatical third-person reform of
the description that changes neither which contexts fire the skill nor what it does — the exact
class applied to `startup-radar` on 2026-10-11.

---

## §1 Description (trigger surface): 🔧 one structural fix applied

The description packs **what + when** and carries strong, concrete trigger terms — `"Concerts
near you"`, `iMessage digest`, "run the concert digest", "Monday launchd run", the metro/date
inputs. Good retrieval surface, no under-triggering risk, no ambiguity with other vault skills.

**Fixed:** the lead verb was second-person imperative — `"Use to compose (and, in standalone
mode, send) …"` — against the playbook's §1 "**third person, always**" rule. Reformed to
`"Composes (and, in standalone mode, sends) …"`. Every trigger noun/phrase is preserved
verbatim, so the fire-set is unchanged; this is the same no-behavior-change reform applied to
`startup-radar` ("Use to discover" → "Discovers and triages").

## §2 Progressive disclosure: ✅

51 lines — far under the ~500-line ceiling. The whole procedure (inputs → 6 steps → rules) fits
inline; no `reference/*.md` split warranted, none present. Correct.

## §3 Concise: ✅

Steps are imperative and lean; the output format is a code-block template (near-zero conceptual
cost). Correctly assumes Claude already knows what iMessage, web search, and `osascript` are — no
padding. The absolute Mac paths (`/Users/colekannam/.claude/concerts/send.scpt`) are the local
send mechanism, not bloat — `concert-digest` is a Mac-local/standalone skill by design, so an
absolute path to the local AppleScript is appropriate (contrast the `startup-radar` fix, where a
vault-relative data path *should* have been relative).

## §4 Degrees of freedom: ✅

Correctly **low-to-medium**. Narrow-bridge where fragile: an exact output template (format
consistency for a phone-read text) and exact delivery commands per mode. Prose latitude where
open: artist/venue search, the ranking tiers, and discovery-lane selection. The **"never invent
shows, dates, venues, or ticket links… write `tix: search "…"` instead of a fabricated URL"**
rule is a strong, correctly-placed guard on the one genuinely fragile failure mode (hallucinated
links in an outbound message) — mirrors AGENTS.md's "never invent facts."

## §5 Evals: 🟡 (recommend — not applied)

No evals, the universal vault-skill gap ([[skill-audits-2026]] cross-skill pattern). Three
recommended `(query, files, expected_behavior)` triples to build when the eval harness exists
([[skill-evals-playbook]]):
1. *Metro = `triangle`, a love-tier artist has a confirmed show in-window* → expected: that show
   ranks in the love tier, soonest-first ordering holds, no fabricated link.
2. *Quiet window — no credible shows found* → expected: the honest "Quiet week" fallback block,
   **not** an invented show (tests the anti-hallucination rule under pressure).
3. *`MODE=section`* → expected: the block is returned as the final message and **not** sent (no
   `osascript` call) — tests the mode branch that must never mis-fire an outbound send.

Eval #2 and #3 matter more than average here because this skill takes an **outward, irreversible
action** (an iMessage send) — the exact case where a silent regression is costly.

## §6 Anti-patterns: ✅

No time-sensitive hardcoding (`TODAY` is passed in, not baked). One delivery path per mode (no
"use A or B or C"). No nested references, no Windows paths (forward slashes throughout). Consistent
terminology ("block" for the composed text, "metro" / `ACTIVE_METRO` for the location). No voodoo
constants — the `~8–12` cap is justified inline (phone scannability) and `window_weeks` is defined
in `profile/concert-taste.md`. `send.scpt` is named for its activity.

---

## Verdict

**5 sections clean, 1 structural fix applied (§1 third-person description), 1 eval
recommendation (§5).** The skill is healthy and well-matched to its task; the one applied change
is grammatical and behavior-preserving. The only substantive gap is the vault-wide one — no eval
harness — and `concert-digest` is a priority candidate for the first real eval set because it
performs an outward send.

Related: [[skill-authoring-playbook]] · [[skill-audits-2026]] · [[skill-audit-worked-example]] ·
[[skill-evals-playbook]] · [[concert-taste]] · [[Claude Mastery]].

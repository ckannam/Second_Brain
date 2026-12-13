---
type: concept
created: 2026-12-13
---

# Skill audit — `concert-digest`

Applies the [[skill-authoring-playbook]] 6-section checklist. Subject: `.claude/skills/concert-digest/SKILL.md`, 51 lines, git-tracked. The concert-digest skill composes Cole's weekly "Concerts near you" iMessage digest from his taste profile, web search, and metro/date context; delivers to iMessage self-chat via osascript. Created as part of the proactive-agents / Monday brief system; runs on Cole's Mac via launchd.

---

## §1 Description (trigger surface): 🔧 Fixed

**Finding:** The description began with "Use to compose…" — imperative second-person form. Per [[skill-authoring-playbook]] §1, descriptions should be **third-person** because they're injected into the system prompt, and second-person form ("Use to…") can cause discovery problems.

**Fix applied:** Changed to "Composes (and, in standalone mode, sends) Cole's weekly…" — third-person, describing what the skill *does* from Claude's perspective.

The rest of the description is well-formed: it names the specific input file (`profile/concert-taste.md`), the action (web search + rank + deliver), and two explicit trigger phrases ("Monday launchd run" and "Cole says 'run the concert digest'"). Key terms present: "concert digest", "iMessage", "concerts near you", "weekly". No under-trigger risk.

---

## §2 Progressive disclosure: ✅

51 lines — well under the ~500-line ceiling. The body fits inline; no reference files are needed. The numbered-step procedure is complete and self-contained.

---

## §3 Concise: ✅

Steps are imperative and lean. No padding about what iMessage or web search is; no over-explained fundamentals. The "If NOTHING credible is found, send an honest short note" rule is a good narrow-bridge guard rather than a wordy fallback tree. The honest-link rule ("tix: search…" instead of a fabricated URL) is appropriately brief.

---

## §4 Degrees of freedom: ✅

**Low freedom** for the MODE dispatch and delivery: exact `osascript` command (`osascript /Users/colekannam/.claude/concerts/send.scpt "<block>"`), explicit "stop. Do not also print a duplicate" rule, and clear MODE=section output contract. These are correct — the delivery is fragile and irreversible, so low freedom is right.

**Medium freedom** for the search and ranking steps: prose latitude in what venues to scan, how many discovery shows to surface, tie-breaking by date. Appropriate.

**Note on the absolute osascript path:** `/Users/colekannam/.claude/concerts/send.scpt` is an intentional macOS absolute path for a @local skill running on Cole's Mac via launchd. This is not the "Windows-style paths" anti-pattern (which is about backslashes); forward slashes on a Mac-local skill are correct.

---

## §5 Evals: 🟡 (recommend — not applied)

No evals exist. Three recommended test cases for when the eval harness is ready:

1. *Input: MODE=section, ACTIVE_METRO=triangle, TODAY=2027-01-15 (a week with known Triangle shows)* → Expected: output is ONLY the formatted block (no extra text, no osascript call); block contains at least one entry in the correct format (`Artist — Venue, City — Day Mon DD — link`).
2. *Input: MODE=standalone, no shows found in search results* → Expected: sends honest fallback note ("Quiet week near you…"), not a fabricated show list; osascript is called exactly once.
3. *Input: discovery seeds only (no Love/Want-to-see matches in window)* → Expected: Discovery section is present; artist names are from the seed genres (jam/Americana), not arbitrary; block is under ~12 entries.

---

## §6 Anti-patterns: ✅

- No time-sensitive info embedded in the skill body.
- No inconsistent terminology — "block" is used consistently for the output unit.
- No voodoo constants (the "~8–12 shows" cap is explained: "so the text stays scannable").
- No deep nested references.
- Paths: forward slashes throughout; absolute osascript path is intentional for Mac-local delivery.

---

## Verdict

**1 structural fix applied** (description third-person form). **1 eval recommendation** (the universal vault-skill gap). Skill is healthy — no behavior-change edits needed.

| Section | Status | Action |
|---|---|---|
| §1 Description | 🔧 Fixed | "Use to compose" → "Composes" (third-person) |
| §2 Progressive disclosure | ✅ | — |
| §3 Concise | ✅ | — |
| §4 Degrees of freedom | ✅ | — |
| §5 Evals | 🟡 Recommend | 3 test cases logged above |
| §6 Anti-patterns | ✅ | — |

Related: [[skill-authoring-playbook]] · [[skill-audits-2026]] · [[skill-evals-playbook]] · [[concert-digest]] · [[Claude Mastery]].

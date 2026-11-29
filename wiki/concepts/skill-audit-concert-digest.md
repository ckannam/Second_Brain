---
type: concept
created: 2026-11-29
---

# Skill audit — `concert-digest`

Applies the [[skill-authoring-playbook]] 6-section checklist to `.claude/skills/concert-digest/SKILL.md`.
Part of the ongoing audit log in [[skill-audits-2026]].

**Subject:** `.claude/skills/concert-digest/SKILL.md`, 51 lines, git-tracked. Composes (and
optionally sends) Cole's weekly "Concerts near you" iMessage digest: reads
`profile/concert-taste.md`, web-searches artists + local venue calendars for the active metro
within a time window, ranks by taste tier and proximity, and delivers a text-native block.
Two delivery modes: `standalone` (compose + send via osascript) and `section` (compose only,
return block for use in a larger digest). Created as part of the concert-alerts system.

---

## §1 — Description (trigger surface): 🔧 (fixed)

**Finding:** Description opened with the imperative "Use to compose (and, in standalone mode,
send) Cole's weekly…" rather than third-person. Per [[skill-authoring-playbook]] §1 ("Third
person, always"), the discovery surface should read as a capability statement injected into the
system prompt, not as an instruction. The startup-radar audit (2026-10-11) established the same
fix: "Use to discover" → "Discovers and triages."

**Fix applied:** Changed "Use to compose (and, in standalone mode, send)" →
"Composes (and, in standalone mode, sends)" at the top of the description. No trigger keywords
removed; delivery mode note, metro/date inputs, and the "run the concert digest" literal hook
all retained.

**Remaining trigger surface (after fix):** Specific ("run the concert digest"), includes the
iMessage delivery channel, notes the Monday launchd launch context, packs what+when in the
description. Good retrieval surface; no under-triggering risk.

---

## §2 — Progressive disclosure: ✅

51 lines — well under the ~500-line ceiling. The Steps + Rules fit inline; no reference-file
split needed. Inputs section is a compact 4-line block; no context bloat.

---

## §3 — Concise: ✅

Steps are imperative and lean; each does exactly one thing. Rules section is 3 bullets (no
fabrication, no metro override, phone-readable). No padding about what web search is or how
iMessage works. The osascript call in Step 6 is a full, exact command — not over-explained, not
under-specified. Correctly assumes Claude knows what a rank-by-tier sort is.

---

## §4 — Degrees of freedom: ✅

This is a "narrow bridge" skill in the [[skill-authoring-playbook]] sense: an exact, ordered
sequence (inputs → profile read → search → rank → compose → deliver) with clearly bounded
outputs. The osascript command is given verbatim (low freedom = right for a fragile @local
send action). The ranking heuristic (taste tier → soonest date, cap ~8–12) gives Claude
exactly the right amount of latitude for quality judgment without opening the door to
over-creative re-ordering. Mode switch (standalone vs section) is a clean binary. No
under- or over-constraining.

---

## §5 — Evals: 🟡 (recommend — not applied)

No evals exist. Three recommended eval triples when the eval harness is ready:

1. *Query: "run the concert digest; ACTIVE_METRO=triangle, TODAY=2026-08-04, MODE=section."*
   *Files: profile/concert-taste.md (with known artists + triangle venues).*
   *Expected: output is a plain-text block; no markdown bold; starts with "🎵 Concerts near
   you — Triangle"; at least one "Love / seen" or "Want to see" artist listed; no fabricated
   ticket link (must say "tix: search…" or give a real URL from search).*

2. *Query: same inputs but no shows found in the window (search returns nothing credible).*
   *Expected: outputs the honest "🎵 Quiet week near you…" fallback with ACTIVE_METRO filled
   in; does NOT invent a show.*

3. *Query: MODE=standalone.*
   *Expected: osascript command appears exactly as `osascript /Users/colekannam/.claude/concerts/send.scpt "<block>"`;
   output does NOT also print the block as a duplicate message.*

---

## §6 — Anti-patterns: ✅

No time-sensitive info in the skill body (the concert search is live per run). No voodoo
constants (window_weeks comes from the profile, not a hardcoded number in the skill). Delivery
path uses forward slashes. Terminology consistent: "metro," "block," "standalone/section" used
uniformly. The osascript absolute path (`/Users/colekannam/…`) is intentional for a @local Mac
skill with a known fixed path — not an anti-pattern. No `utils`/`helper` naming.

---

## Verdict

5 sections clean, 1 structural fix applied (§1 description → third person), 1 eval
recommendation (§5 — needs harness). Skill is healthy; the description fix closes the
one conformance gap shared with `startup-radar`.

Related: [[skill-authoring-playbook]] · [[skill-audits-2026]] · [[skill-audit-worked-example]] ·
[[skill-evals-playbook]] · [[Claude Mastery]]

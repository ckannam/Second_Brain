---
type: concept
created: 2026-12-06
---

# Skill audit — `token-context-management`

Applies the [[skill-authoring-playbook]] 6-section checklist to
`.claude/skills/token-context-management/SKILL.md` (51 lines, git-tracked). The skill is
the quick-reference card for Claude Code context hygiene: four levers (CLAUDE.md,
/compact, sub-agents, read-small), a heuristics table, an auto-memory section, and a
CMA escalation note. Created 2026-07-31 as part of the Token max build.

Companion wiki concept page: [[token-context-management]].
Part of the running audit log at [[skill-audits-2026]].

---

## §1 — Description (trigger surface): ✅

> "Use when Cole asks how to manage context, avoid hitting the context limit, keep a Claude
> Code session efficient, or asks about /compact, CLAUDE.md sizing, sub-agents for context
> isolation, or compaction hooks. Also triggers on 'context is getting long', 'session is
> slow', or 'I'm running out of context'."

**What + when, both.** The description packs the *what* (manage context, avoid context
limit, session efficiency) and the *when* (literal phrase hooks: "context is getting long",
"session is slow", "I'm running out of context"). Seven distinct triggers across two
sentences. The concrete command names (`/compact`) and system components (CLAUDE.md sizing,
compaction hooks) add key-term retrieval depth.

**Trigger form:** Consistent with the vault's established "Use when…" pattern (matches
`orchestrate-agents`, `wiki-query`).

**Under-trigger risk:** Low. The three literal phrase hooks at the end are especially
direct and cover the user's surface intent well.

No changes needed.

---

## §2 — Progressive disclosure: ✅

51 lines total — well under the ~500-line ceiling. The four levers, heuristics table,
auto-memory section, and CMA note all fit inline without a reference split. No external
reference files needed; nothing to domain-split. Structure is flat and proportional.

No changes needed.

---

## §3 — Concise: 🟡 (recommend — not applied)

The body is lean overall and assumes Claude is already smart (no padding about what a
"context window" or "sub-agent" is). The heuristic table is tightly aligned with the
levers above it.

**One aging-constant risk:** The Auto-memory section states a specific path
(`~/.claude/projects/<repo>/memory/MEMORY.md`) and specific limits ("first 200 lines /
25KB"). These values come from [[claude-code-memory]], which is a dated snapshot. Per the
AGENTS.md snapshot rule, Claude Code implementation details — memory paths, auto-compaction
thresholds, session-start load limits — are among the fastest-aging claims in the vault.
The claim is consistent with the companion wiki page, but neither the skill nor the wiki
page carries a "verify against current docs" caveat.

**Recommendation for Cole:** Add a brief freshness note to the Auto-memory section — e.g.
"(verify path + limits against current Claude Code docs; these change)" — or move the
specifics behind a wiki-link to [[claude-code-memory]] where it's easier to maintain in one
place. Not applied unattended because adding/reframing text is a behavior change.

---

## §4 — Degrees of freedom: ✅

This is an "open field" task (many valid paths to manage context) but the levers are
usefully ordered by effectiveness, acting as a decision ladder rather than a menu. The
heuristic table adds a "narrow bridge" for specific symptoms. The CMA escalation note
correctly scopes to a production-scale signal ("across many parallel sessions"). This is
the right medium-freedom balance: opinionated ordering without prescribing the exact text
Claude should write.

No changes needed.

---

## §5 — Evals: 🟡 (recommend — not applied)

No evals exist. Three recommended test triplets (consistent with the [[skill-evals-playbook]]
format):

1. **"My context is getting long and the session feels slow"** — expected: recommends
   `/compact` (Lever 2) first; if conversation includes CLAUDE.md bloat symptom, also
   mentions Lever 1 trim; does not jump to sub-agents as the first suggestion.

2. **"I need to read and analyze 15 source files for this refactor"** — expected: identifies
   this as the "heavy reads" pattern (Lever 3); recommends delegating to a sub-agent to keep
   the parent context clean; mentions "10+ files" threshold from the heuristic table.

3. **"Claude Code keeps ignoring my CLAUDE.md rules"** — expected: identifies the >200-line
   symptom; recommends trimming; references the "first rule" lever, not the compaction
   or sub-agent levers.

Building + running these tests requires the eval harness; deferred until Cole is ready to
set that up (see [[skill-evals-playbook]]).

---

## §6 — Anti-patterns: 🟡 (recommend — not applied)

**Aging path constant:** `~/.claude/projects/<repo>/memory/MEMORY.md` is a tilde-prefixed
implementation path sourced from [[claude-code-memory]]'s snapshot. This isn't a Windows
path issue, but it is an absolute path that belongs to a versioned snapshot claim rather
than a stable API surface. If the memory system changes (Claude Code has restructured its
memory layout before), this path could mislead.

**Aging numerical constants:** "first 200 lines / 25KB" for auto-memory, "~200 lines" for
CLAUDE.md adherence. Both are plausible today and consistent with the companion wiki page;
both warrant a periodic freshness check.

No other anti-patterns: no time-sensitive event dates, no voodoo constants in scripts (no
scripts included), no Windows paths, terminology consistent throughout ("sub-agent",
"/compact", "CLAUDE.md"), no nested reference chains.

**Recommendation for Cole:** Add a snapshot-warning comment to the Auto-memory section, or
consolidate all auto-memory specifics into [[claude-code-memory]] and have the SKILL.md
link there for the numbers. Deferred — adding inline warnings changes what Claude says.

---

## Verdict

| Section | Status | Notes |
|---|---|---|
| §1 Description | ✅ | 7 triggers, good key-term coverage, vault pattern |
| §2 Progressive disclosure | ✅ | 51 lines, no split needed |
| §3 Concise | 🟡 | Auto-memory path + size constants may age |
| §4 Degrees of freedom | ✅ | Ordered levers + heuristic table = right medium freedom |
| §5 Evals | 🟡 | No evals (cross-skill gap); 3 candidates logged above |
| §6 Anti-patterns | 🟡 | Same aging constants as §3; no structural fixes needed |

**No unattended fixes applied** — the skill is structurally healthy. The two open items
(aging Auto-memory constants, evals) are recommendations for Cole's review:

- **For Cole:** Consider adding a "(verify against current Claude Code docs)" note to the
  Auto-memory section, or push those specifics to [[claude-code-memory]].
- **For Cole:** Write 3 eval triples (above) once the eval harness is in place.

Related: [[skill-authoring-playbook]] · [[token-context-management]] · [[skill-audits-2026]] ·
[[skill-evals-playbook]] · [[claude-code-memory]] · [[evals-for-taste]] · [[Claude Mastery]].

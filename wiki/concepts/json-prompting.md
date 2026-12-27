---
type: concept
---

# JSON Prompting

Writing a prompt as a **structured JSON object** — explicit named fields instead of one freeform
sentence — to get more **control, consistency, and repeatability** out of a generative model.
Instead of *"a watercolor poster of a fox, mountains behind, big bold title FOREST FEST"* you hand
the model `{"subject": "fox", "style": "watercolor poster", "background": "mountains",
"text": {"content": "FOREST FEST", "weight": "bold"}}`. Same request, but every requirement now
sits in its own slot the model can't blur together.

## Why it works

The win isn't magic tokens — it's **constraining the representation**. A labeled schema (a) forces
*you* to say each requirement explicitly rather than hope one run of prose covers it, (b) gives the
model unambiguous slots so independent attributes stop bleeding into each other, and (c) makes the
prompt **diff-able and reusable** — change one field, hold the rest fixed, and you get a controlled
variation instead of a re-roll. It is the same instinct as [[agentic-dsl]] (constrain an agent's
*plan* to a typed language for legibility and faithful execution) and [[html-over-markdown-specs]]
(a more structured spec is easier to check and to honor), applied one level down to a single
generation call. The common thread across all three: a structured representation is easier for both
a human and a model to spot-check and hold stable — [[mechanism-over-output|structure over vibes]].

## Where it pays off

- **Image / media generation — the strongest case.** Freeform image prompts are notoriously
  order- and phrasing-sensitive, and **text-in-image** (getting the model to render an exact string,
  spelled correctly) is a classic failure mode. A JSON prompt that pins `text.content` separately
  from style and layout is markedly more reliable. From [[nano-banana-2-antigravity-json-prompting]]:
  a [[claude-code-skills|skill]] has Gemini 3.1 Pro in [[antigravity]] **auto-craft** the JSON prompt
  for [[nano-banana-2]], producing consistent images every time — note the pattern of *one model
  writing the structured prompt for another*. Also surfaces in [[nano-banana-2-claude-code-10k-websites]]
  and [[website-building-with-ai]], where structured specs drive consistent generated assets.
- **Structured extraction / classification.** When you want the *output* as data, describing the
  desired object in the prompt (field names + types + allowed values) raises the chance the model
  returns parseable, schema-conformant JSON. (When the API offers native **structured outputs /
  tool-call schemas**, prefer those — they enforce the shape rather than merely request it; see
  below.)
- **Repeatable pipelines.** Any place a prompt is a reusable template with a few moving parts —
  batch jobs, a skill that fills fields from context — benefits from the named-slot discipline.

## When it does *not* help (the honest limits)

- **It is still a text prompt.** The JSON is serialized back into tokens; the model is not "running"
  it. Over-nesting or inventing elaborate keys can *waste* tokens and even confuse a model that
  wasn't trained to expect that structure. Match the structure to real, separable requirements — a
  three-word ask does not need a schema.
- **Prefer first-class mechanisms when they exist.** For guaranteed-shape *output*, a provider's
  structured-output / JSON-mode / tool-schema feature beats hand-rolled "please return JSON"
  prompting. For an agent's *plan*, a real constrained language ([[agentic-dsl]]) is the stronger
  form. JSON prompting is the lightweight, provider-agnostic middle option.
- **Not a correctness guarantee.** Structure improves consistency; it does not make a wrong model
  right. The [[prompt-engineering-playbook]] fundamentals (clear task, examples, context) still do
  the heavy lifting — JSON is a delivery format for them, not a replacement.

## Rule of thumb

Reach for JSON prompting when a request has **several independent attributes that keep bleeding
together**, when you need **text rendered exactly**, or when the prompt is a **reused template**.
Skip it for simple one-shot asks, and graduate to native structured outputs or a DSL when the
guarantees matter.

For prompting more broadly, see the Anthropic [[prompt-engineering-playbook]] and
[[the-prompting-playbook]] (Code with Claude batch). Related: [[agentic-dsl]] ·
[[html-over-markdown-specs]] · [[website-building-with-ai]] · [[nano-banana-2]] · [[antigravity]] ·
[[claude-code-skills]] · [[Claude Mastery]].

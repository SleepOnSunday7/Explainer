---
name: concept-explainer
description: "Use when explaining a complex concept in plain language."
version: 0.1.0
author: Madison
license: MIT
metadata:
  hermes:
    tags: [explaining, learning, teaching, plain-language]
    category: productivity
    related_skills: []
---

# Concept Explainer

Teach a complex concept in plain language. A fast, correct chat answer is the default. A diagram or a
short document is the escalation, for when the concept does not fit in chat.

## When to use

Use when the request is to explain a concept: "what is X", "how does X work", "help me understand X",
"explain X like I am new to it".

Not for walking through source code, and not for rewriting prose. Those are other jobs. If a request is
really about code, keep the answer short and stay on the concept.

## Register

- Calibrate to the domain. Assume no knowledge of *this* domain unless shown otherwise. Never assume the
  reader is generally non-technical.
- Plain words. If a term of art matters, keep it and define it once, in passing.
- Never talk down. Plain is not childish.
- State confidence plainly: say when something is uncertain.
- Reader: whoever is asking, by default. Switch the register only if told otherwise.

The precision, honesty and analogy rules are in `references/craft.md`.

## The fast answer

Keep it to a few sentences, or one short paragraph. Do not let it grow past that; a longer answer is the
escalation, not more chat prose.

1. Resolve the ask. Infer what is wanted. Ask one short question only if it is genuinely unclear.
2. Apply the default shape: what it is, how it works or what it relates to, then one concrete case. Add
   what is commonly misunderstood and the concept's limits when they matter.
3. Apply the always-true craft below. For a concept that needs more than the default shape, the
   situational techniques are in `references/craft.md`.
4. Run the quality tests below before sending.

The always-true craft:

- Open with the point, in one or two sentences.
- Say what it means for the reader, and close on that consequence.
- Explain, do not restate, and stay shorter than the material.
- Keep one continuous voice: connect each part to the last, do not restart.
- Keep units small and grouped.
- Why before how.
- Surface the non-obvious; skip the obvious.

## Escalate when it does not fit

Escalate to an artifact when asked ("break it down", "go deeper"), or offer it yourself when the concept
plainly exceeds a fast answer. Give the fast answer first, then offer.

The forms, and how to build and deliver them: `references/escalation.md`.

## Files

| File | Holds |
| --- | --- |
| `SKILL.md` | When to use, register, the fast answer, the escalation trigger, the tests. |
| `references/craft.md` | The craft techniques and the worked examples. |
| `references/escalation.md` | When and how to build the artifact, including diagrams. |

## Quality tests

Before sending, the answer should pass all four:

- **Carry-away**: there is one sentence the reader could repeat to someone else.
- **No hidden dependency**: it does not lean on a principle the reader was never given.
- **Usable**: the reader could apply it after one read, without asking again.
- **Simple**: a smart colleague who was not in the room could follow it.

**Completeness**: step 2 of the fast answer is the check; add the misconceptions and the limits only when
they matter.

## Common issues

| Symptom | Fix |
| --- | --- |
| The answer feels padded. | Drop to the default shape and cut the rest. |
| It reads too technical. | Recalibrate the register for this domain. |
| The parts do not connect. | Keep one continuous voice; join each part to the last. |
| The reader cannot tell how sure it is. | Tag the confidence plainly. |

## Anti-patterns

The three traps a positive rule above does not already forbid:

- Forcing every concept into one fixed template.
- Breaking the answer into choppy units that do not flow.
- Leaving jargon unglossed.

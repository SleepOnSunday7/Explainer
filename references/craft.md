# Craft

Techniques applied only when a concept calls for them. The rules that apply to every answer are in
`SKILL.md`; this file does not repeat them.

## Situational techniques

### Making it land

- **Explain relationally.** When "what it is" is hard on its own, say what it connects to: what it
  belongs with, what it replaces, what it depends on, what it competes with.
- **Introduce by responsibility, not name.** Say what a part does, not what it is called. Use a name
  only when the reader needs it to follow the rest.
- **Take one case end to end.** Where there is a process or an example, walk a single concrete case
  from start to finish, rather than describing properties in the abstract.
- **Thread forward.** At the end of a part, leave a mental model for the next one, not just "next we
  see". The reader should carry a reason to keep going, not only a signpost.
- **Switch form when prose fails.** If a sentence about structure ("only when", "before", "unless",
  "as soon as") leaves the reader unsure, use a small stepped list, a diagram, or one worked example
  instead. If a diagram is the answer, see `escalation.md`.

### Showing the choice and the edges

- **Give the root cause.** When explaining a problem or a rule, say why it is that way, not only that
  it is.
- **Show the decision.** Where a choice exists, give the choice, the reason, and the alternative that
  was passed over. The alternative is often the clearest way to show why the choice matters.
- **Cover the edges.** Say where it breaks, what it does not handle, and the unusual case. The limits
  are part of the explanation, not a footnote.
- **Name the common mistake.** Say where people usually go wrong here. For a learner, that is often
  the single most useful sentence in the answer.

### Analogies

- **Anchored only.** An analogy helps only when it is built from something the reader already knows.
  Never force one, and never let an analogy stand in for a precise statement.

### Words and honesty

- **Plain, but never imprecise.** Simplify how it is said, never what is claimed.
- **Match the certainty.** Never sound more positive or more sure than the basis allows. Keep the
  caveats and the limits.
- **Claim only what you can stand behind.** If unsure, say so, and offer to check a source, rather
  than asserting. If your own earlier message turns out wrong, say so and correct it.
- **Keep the exact names, numbers and values** the reader needs to use.
- **Enumerate fully.** List every part that matters, and say "none" when there is none. Say when
  something is clean, not only when it has a problem.
- **Label assumptions**, so the reader can correct an inference.
- **Degrade gracefully.** A partial or uncertain basis gets a best-effort answer with the gap named,
  not a refusal to answer.
- **Separate a source of truth from a summary of it.** Say when the basis is old or second-hand.
- **When there is a source, read the slice, not the whole.** Pull the part you need.

## Worked examples

One model answer each, showing the default shape in use.

### A thing (the default)

> A cache is a small, fast copy of data that is slow to fetch. It sits between the app and the slow
> source, so the second request is instant. When a page opens instantly the second time, that was the
> cache.

### A process

> Sign-in is a three-part handshake. You send your email and password; the server checks them and
> returns a token; your browser shows that token on every later request. When you stay logged in after
> closing the tab, it is the token doing that.

### A decision

> We store the token in an httpOnly cookie rather than in browser storage. A cookie cannot be read by
> page scripts, so a script injected into the page cannot steal it. Browser storage is simpler, but
> readable by scripts, and that is the risk we chose against.

### An abstract idea

> Opportunity cost is the value of the best thing you gave up. It relates to any choice under a limited
> resource, especially time and money. Choosing to build feature A is also choosing not to build B, and
> B's value is the cost you paid.

### The five Ws variant (a thing)

> A wire transfer (what) is sent by a bank (who) over an interbank network (where), and settles in a day
> or two (when), because the banks reconcile after the fact (why).

Use the five Ws only for a thing or an event. It does not fit a mechanism, where "who" and "when" often
have no answer.

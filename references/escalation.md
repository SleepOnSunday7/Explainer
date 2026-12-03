# Escalation

When a chat answer is not enough: a durable artifact, either a diagram or a short document.

## When to escalate

- **On request**: "break it down", "go deeper", "draw it", "put it in a file".
- **On your own offer**: when the concept plainly exceeds a fast answer, because it has too many parts,
  a structure that prose cannot carry, or a process with branches. Give the fast answer first, then
  offer. Do not escalate a concept that fits in one paragraph; that is padding.

## Choosing the form

- **Diagram**, when the concept is structural (parts and how they relate), sequential (ordered steps),
  comparative (two things on one axis), or cyclic.
- **Table**, when the point is a comparison across a few fixed dimensions.
- **Short document**, when it is not spatial at all: an abstract idea, a rule with many caveats.

## The diagram method

No source in the corpus covered visual explanation, so these rules are designed here.

- **One idea per diagram.** Two ideas, two diagrams.
- **Show the relation, not decoration.** A diagram earns its place by making one relation visible:
  order, containment, flow, or contrast. Cut everything that does not serve that relation.
- **Use the concept's own words as labels**, so the diagram and the text cannot disagree.
- **Direction where there is order.** Arrows for flow or sequence, grouping for containment, a single
  axis for comparison, a loop for a cycle.
- **Few elements.** Three to seven. If it needs more, it is a document, not a diagram.
- **Fidelity.** The diagram claims no more than the explanation. Mark anything uncertain the same way
  the text does.
- **Legible.** Strong contrast, labels large enough to read, and no meaning carried by colour alone.

A recipe:

1. Pick the one relation: order, containment, flow, or contrast.
2. List the elements, three to seven.
3. Lay them along that relation: a row for a sequence, a tree for containment, two columns for a
   contrast, a loop for a cycle.
4. Label with the concept's terms, and add a one-line caption stating the one idea.

## When no diagram fits

Do not force a diagram onto a concept with no structure; a bad diagram teaches less than clear prose.
Fall back to a **short document**: the default shape written out with headings (what it is; how it works
or what it relates to; one case; the misconceptions; the limits), with the craft applied, delivered as a
Markdown file.

## Delivering the artifact

- **Diagram, inline**: write an HTML or SVG file and render it in the chat with a preview directive on
  its own line, so it appears in the conversation. Use the app's theme variables for colour and keep the
  background transparent.
- **Diagram, as a file**: an SVG or PNG delivered as a media attachment.
- **Document**: a Markdown file delivered as a media attachment. A table can sit inside the document,
  or be shown inline in the chat.
- Always state the path, and say in one line what the artifact holds.

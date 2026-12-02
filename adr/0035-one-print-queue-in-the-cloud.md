# ADR-0035: One print queue, in the cloud

Status: **Accepted** · Amends [ADR-0009](0009-codes-and-tags.md)

## Context

Labels waiting for a sheet were kept in one browser, per organisation. A
person with two organisations (ADR-0034) and their own designed labels
(ADR-0036) had several queues, and a label queued on the phone was not on
the PC that prints.

## Decision

**One queue per person, in the cloud.** A new `labels` function and table
(`MkLabels`, key: the person's Cognito sub) hold it. Each entry is a code
label (code, size, title, from which organisation) or a designed label (its
id, size and copies). `labels(op, args)` reads and `changeLabels(op, args)`
writes, on the caller's own rows only.

**The sheet packs both.** The packer takes a code label's cell or a
designed label's own size; the queue prints on plain A4 sticker paper with
cut guides, as before. "Printed" takes the printed entries out, a design's
copies one by one.

**What stays in the browser:** how far down the part-used sheet was cut,
because that is the sheet in this printer.

A queue kept in a browser before moves to the cloud once, the first time
the queue is read there.

**From claude.ai** a chat may add labels to the queue, after the person's
yes. It never prints and never empties the queue.

## Consequences

- The same queue on every device; a phone can queue, the PC prints.
- The queue is personal: two people in one organisation have two queues,
  as two desks would.

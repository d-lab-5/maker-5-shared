# ADR-0032: A product is sketched by hand on the edge

Status: **Accepted** · Builds on [ADR-0005](0005-files-given-to-the-chat.md) and [ADR-0006](0006-a-person-decides-a-proposal.md)

## Context

A product starts on paper: boxes for the boards, lines for the wires, a note
beside a connector. Until now a person typed the model, dropped a file for
the chat, or told the chat what to add. A drawing said more than the words,
but it reached the edge only as a photo, which the chat could not see.

A pen tablet or a touch screen draws straight into the browser. The browser
gives a page the pen's position and pressure through Pointer Events, with
the operating system's own driver; nothing needs installing.

## Decision

**The edge has a Sketch tab.** A board of 1600 × 1000 units, drawn with a pen,
a finger or the mouse:
- harder pressure draws a wider line;
- a palm on a touch screen is ignored while the pen is near;
- the pen's other end, or the Eraser, removes the strokes it touches;
- four colours, undo and redo, and a name for each sketch.

**The strokes are the source.** A sketch is kept with its product, privately,
in `<product>/sketches/<id>/` (`sketches.py`):
- `strokes.json`: each stroke a colour from a fixed list and its points as
  `[x, y, pressure]`, numbers only, checked and kept on the board;
- `sketch.svg`: drawn by the edge from those numbers, so nothing in it comes
  from the page as text but the name, escaped;
- `sketch.png`: the page's picture of it, checked as a PNG of at most 2 MB.

**The chat sees the sketch and proposes what it shows.** `sketches(product)`
lists them; `sketch(product, id)` gives the chat the PNG as an image. The chat
says what it sees and adds blocks, modules and interfaces with the tools it
has, each one confirmed by the person (ADR-0006). A sketch never changes the
model by itself. **Ask the chat about it** on the tab starts that conversation.

**A push publishes the sketches with the design.** `prepare` writes them as
SVG into `hardware/sketches/` of the product's repository (ADR-0017).

**They stay on the edge otherwise.** A sketch is not synced to the cloud: the
cloud has no file store per workspace yet.

## Consequences

- A product can be started with a pen in a minute, and the chat turns the
  drawing into the model with the person, step by step.
- The SVG is safe to show and to publish however the page was tampered with;
  only the PNG, which the chat sees, comes from the page, and it is checked
  as a picture.
- Another computer sees a sketch only through the repository, until the cloud
  keeps workspace files.
- A sketch is a drawing, not a schematic: the wires on the Hardware canvas and
  the model stay the truth.

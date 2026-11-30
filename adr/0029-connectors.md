# ADR-0029: Connectors, picked from a page of drawings

Status: **Accepted** · Amends [ADR-0019](0019-article-categories-in-two-levels.md)

## Context

Cables and power supplies fill drawers, and they differ only in their ends. A name like "USB cable" or "power supply 12 V" says too little: is it USB-C to USB-A, is the barrel 5.5 × 2.1 or 5.5 × 2.5? There are dozens of audio, video, USB, mains, DC and board connectors. Few people know them all by name, and many look alike.

## Decision

**The connectors are a vocabulary in the ontology:** the SKOS scheme `m5:Connectors`, in eight groups: USB, video, audio, mains, DC, inside a PC, network and radio, and on a board.
- **93 connectors.** Each has a code (`skos:notation`, such as `usb-c` or `barrel-55-21`), a name in en/de/fr, the words people search by (`skos:altLabel`: "hohlstecker", "kaltgeräte", "type-c"), and how to tell it from its look-alikes (`skos:definition`).
- **An article has them** with `m5:hasPlug` or `m5:hasSocket`, both sub-properties of `m5:hasConnector`. SHACL allows only concepts of `m5:Connectors`.
- **The lists for the backend and the site** are generated from the Turtle by `sync-ontology.mjs`, as the categories are.

**An article stores its connectors** as `connectors: [{ c, side?, n? }]`:
- `c` is the code;
- `side` is plug or socket;
- `n` is how many.

A cable lists both ends, and a power strip its six sockets. An admin saves them (`articleConnectors`, with two-step sign-in).

**The page `/connectors/`** shows every connector by group:
- **a drawing of its face,** as you look into it: the outline and the contacts, to scale, with a scale bar and the size. Jacks and banana plugs are drawn from the side, where their rings tell them apart.
- **The drawings** are in the edge's Fritzing breadboard style: flat colours, an outline a shade darker, metal with a sheen, small contacts gold. The geometry is ours (`lib/connectorFaces.ts`). The Fritzing library itself is CC BY-SA and has no plug faces;
- **search** in any language;
- **with an organisation:** how many articles have each connector, linked to them on Materials (`?conn=`). A group code finds all of its connectors;
- **with `&pick=<article>`,** it is the article's picker. Tap the connectors, say plug or socket and how many, and save.

**The article's details** show its connectors as small drawings, each linking to everything else with that connector. An admin gets **Pick connectors**.

**The stock search finds connectors** by any name or alias, on the site and in claude.ai's `stock` tool, which also takes a `connector` code.

## Consequences

- "Which cables have USB-C on one end?" and "which power supply fits this 5.5 × 2.5 jack?" are one filter away.
- **A new connector** is a row in the ontology and a face in `connectorFaces.ts`. A test fails while either is missing.
- **The drawings are schematic.** Sizes are to scale, but details such as the exact contacts are simplified. A photo of the article itself stays the article's picture.

**Amended (2026-11-30):**
- **claude.ai picks connectors too:**
  - `connectors` looks them up in any language;
  - `set_connectors` adds to an article's list, or replaces it, after the person said yes.
- `articleConnectors` is among the chat's operations (ADR-0025), and stays an admin's with two-step sign-in. A member's chat is refused, as on the site.
- The page has a way back: to the stock, or to the article while picking.
- **The edge's chat has them too:**
  - `connectors` reads the edge's own copy of the ontology;
  - `stock` takes a `connector`;
  - `set_connectors` waits for Confirm on the edge's page.

  The cloud takes it (`materials/article/connectors`) only while the person who linked the edge is an admin with two-step sign-in, as with an intake check-in.

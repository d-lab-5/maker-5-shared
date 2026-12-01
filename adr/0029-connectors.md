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

**Amended (2026-12-01):**
- **A ninth group, cards:** the slots of a card reader. SD/MMC and microSD (T-Flash) move there from "on a board", and Memory Stick, Memory Stick Duo, xD-Picture Card, CompactFlash, the smart card (ISO 7816) and the mini, micro and nano SIM join them. 112 concepts in all, groups included.
- **European mains, by system:**
  - Schuko is named as what it is: type F, CEE 7/3 socket and 7/4 plug;
  - new: the French type E (CEE 7/5 and 7/6), the hybrid E/F plug (CEE 7/7) and the unearthed contour plug (CEE 7/17).

  Old equipment often has a plug of one system only, so the difference matters.
- **`m5:fitsInto`:** a plug of one connector goes into a socket of another. The hybrid, contour and Euro plugs fit German and French sockets; an old Schuko-only or French-only plug fits only its own.
  - The generated list carries it as `fits`.
  - Link to's fit check uses it (`plugsInto`, dlab5-inventory v0.3.0, ADR-0030).
  - claude.ai's and the edge's `connectors` return it.
- **A tap opens a connector's details:**
  - its face, large, with the pins numbered where the drawing shows them;
  - the pin table, its standard and rating;
  - what its plug also fits, and what its socket also takes.

  The data is the site's `lib/connectorDetails.ts`. Only sure facts are in it; a connector without an entry shows its card's text. `?c=<code>` opens the details at once.
- **A tenth group, IKEA lighting:** the small two-pole 24 V plug of IKEA's cabinet and furniture lights, which goes into ANSLUTA and TRÅDFRI drivers, and the mains cord into such a driver. A brand's own system earns a group when people sort their things by it. These drawings are approximate, drawn from the plug rather than a published drawing. 115 concepts in all.
- **An eleventh group, batteries:** the cell sizes (AA, AAA, C, D, the 9 V block, flat 4.5 V, 18650, 21700, 26650, 14500, 16340/CR123A, the coin cells CR2032, CR2025, CR2016, CR2450, CR1220 and the LR44 button cell) and the leads of battery packs. XT30, XT60, XT90, Deans and JST RCY move here from DC power, their codes unchanged, and Tamiya joins them. A holder has a size as its socket, a cell as its plug. **No size fits another:** a 14500 goes into an AA holder but gives more than twice the voltage, and a CR2025 sits loose in a CR2032 holder. The details say so as warnings. A battery's datasheet size (ADR-0031) sets its connector.
- **Composite video gets its own connectors** in the video group: a single yellow RCA video jack, which fits plain RCA both ways since it is the same plug, and the composite AV trio (yellow video, white left, red right audio, the French "entrée CVBS") as one connector.
- **Wired-in mains:** a cable ending in 2 bare wires (L, N) or 3 (L, N, PE), and mains screw terminals with 2 or 3 poles. A cable fits a terminal with as many poles or more, and a lever terminal; two wires without earth are for double-insulated devices only, which the details say.
- **A group of lamp bases:** E27, E14, E40, the bayonets B22d and B15d common in France and Belgium, GU10, GU5.3, G9, G4, GY6.35, R7s and G13, after IEC 60061. A lamp holder has the base as its socket, the bulb as its plug, and no base stands in for another. A light's datasheet base (ADR-0031) sets its connector, as a battery's size does.

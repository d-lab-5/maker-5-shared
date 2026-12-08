# ADR-0030: The stock is the shared inventory module

Status: **Accepted** · Amends [ADR-0008](0008-stock-lives-in-tables.md), [ADR-0009](0009-codes-and-tags.md), [ADR-0027](0027-one-place-for-each-thing.md)

## Context

DigitalHome.Cloud wants what Maker-5's stock does for its home inventory: labels with a QR, a phone scanner that identifies, checks in and out, and puts a thing in its place.
- **DigitalHome.Cloud** keeps a home's equipment (REC and Brick) and its wine cellar.
- **Maker-5** keeps electronics and sanitary stock.

Some devices are in both systems. A PC runs Maker-5's tools and is part of the home's network. It is the same thing in two contexts.

Copying the stock code into the other product would mean every fix made twice.

## Decision

**The stock rules and the store are a package, `@dlab5/inventory`.**
- **Where it lives:** the public repository d-lab-5/dlab5-inventory, under AGPL-3.0 as Maker-5. DigitalHome.Cloud takes on the AGPL's duties for what uses it.
- **How a product gets it:** from a tag (`github:d-lab-5/dlab5-inventory#v0.1.0`). The package builds itself on install.
- **What it holds:** what was `backend/amplify/functions/materials-shared`, moved:
  - articles, units, boxes, codes and the intake;
  - orders, documents, pictures, datasheets and connectors;
  - their tests (59 there, against a Maker-5-shaped and a DigitalHome-shaped profile).

**A product's own choices are its profile** (`materials-shared/profile.ts` here):
- the label host and the families (M5, DHC);
- the categories and connectors from the ontology;
- the workspaces;
- the SHACL check;
- other systems' labels.

The files in `materials-shared` re-export the package, after the profile.

**Another system's label is recognised, never bound.**
- A `…digitalhome.cloud/T/…` label scanned here resolves as `foreign`, with whose it is.
- The scanner says the thing comes from there. It is never kept as a QR alias of something here.
- Importing it, after an organisation is linked to a home once, comes later.

**Link to.** A thing can serve another without being inside it:
- `powers`: a power supply and a PC; a PoE switch and an access point;
- `connects`: an HDMI cable and a TV;
- `serves`: a remote, a dock.

How it works:
- The link is kept on both units (`links`, `linkedBy`), logged on both, and undone the same way (`linkUnit`, `unlinkUnit`).
- When both articles list their connectors (ADR-0029), the answer says whether they plug together.
- The scanner has a **Link to** mode: scan the one that serves, pick how, then scan the other or pick it from a list. The unit card has Link to as well.
- **A target is scanned or picked, never typed.** Move, Put in and Link to open the camera at once and list the boxes and devices under a search box.
- The unit's card shows "powers …" and "powered by …".
- claude.ai sets links with `link_units`, after a yes.
- Inside another thing stays Put in (`installedIn`, ADR-0027).

**Rooms.** A product with a twin lets places go up to its rooms: a box of kind `room` carries the IRI of a space in the twin, holds cabinets and benches, and goes into nothing. Maker-5 has no rooms (`rooms: false`).

## Consequences

- A fix to the scanner rules or the store is made once and taken by both products with a new tag.
- **A product's tests now cover only its own side:** the profile, the handlers, MCP. Maker-5's backend runs 39; the moved ones run in the package.
- **Changing the store means a release of the package,** then a dependency bump here. A local `npm i ../dlab5-inventory` tries a change first.
- **The web side** (scanner, camera, flows) is in the package since v0.6.0, as `@dlab5/inventory/react` (with `labels.css`), built for DigitalHome.Cloud's scanner; this site moves onto it in a later release. v0.6.0 also adds space rights (`seesSpace`, `worksSpace`) and a profile without counted parts (`tracking`), neither of which changes Maker-5.

# ADR-0027: One place for each thing: nesting by scan

Status: **Accepted** · Amends [ADR-0011](0011-boxes-hold-parts-and-their-artifacts.md) and [ADR-0023](0023-orders-expected-until-scanned.md)

## Context

Boxes could already sit in boxes, a unit in a box, and a unit in another unit (the SD card in the Pi). But:
- nothing on the phone moved a thing by scanning it;
- a unit installed in another unit could still keep its own box, so it had two places;
- a drawer could be put into a bag;
- counted parts could not move from one box to another.

And where a thing *is* was only its direct place. A power supply in a PC said nothing about the cabinet the PC stands in.

## Decision

**One direct place for each thing.**
- A unit is **stored in** a box, or **installed in** a unit, never both. Installing it removes its box, and putting it in a box removes its parent.
- A box is stored in at most one box.
- The ontology says the same: `m5:storedIn` and `m5:installedIn` are functional, and SHACL refuses a unit with both.

**Where it is located follows.**
- `m5:locatedIn` is transitive, with the chain `installedIn ∘ locatedIn`. The power supply installed in the PC is located wherever the PC is: Box 3, the drawer, the cabinet.
- `locatedIn` itself is not functional. OWL 2 DL allows no cardinality on a property that is transitive or built from a chain; the functional one is `storedIn`.
- The site shows the path, innermost first: "PC · Box 3 · Drawer 1 · Cabinet 02". It does so on a unit's card, as links, and in an article's units.

**Places nest in order.** Maker5 starts at the cabinet; rooms come later, from DigitalHome.Cloud.
- A **cabinet** or a **bench** is on top and goes into nothing.
- A **shelf** or a **drawer** goes into a cabinet or a bench.
- A **box**, **bag** or **folder** goes into any of these, or into another of its own.
- The kinds are the SKOS scheme `m5:BoxKinds`. Existing nests are kept; the rule applies to new moves.

**Put in, on the phone** (`/scan/?mode=nest`). First the place, scanned or picked from a list. Then thing after thing goes into it, each moved as soon as its label is read, until **Stop**:
- a unit into a box (`checkIn`) or into a unit (`changeUnit`);
- a box into a box (`moveBox`);
- counted parts into a box, from another box or from what is not in a box yet (`moveStock`, new). The person says how many and from where.

What sits inside a thing goes with it. Each move can be undone from the list. Anyone in the organisation may move things, as before.

*Amended:* the place came second at first, with a "same place for the next ones" box to tick. Filling a box that way was not clear, so the place now comes first.

**Take out, on the phone** (`/scan/?mode=out`). Thing after thing, each taken out of what it is in as soon as it is scanned:
- a unit out of its device (`changeUnit`), or out of its box (`checkOut`): it is then with the person;
- a box out of its drawer or cabinet (`moveBox`);
- counted parts out of a box (`checkOut`), after how many.

The unit's card has Put into… and Take out as well, after what the unit is: its article's numbers, links, codes and place.

**An expected order line is checked in on the site** too, without a scan: an admin says where it goes, how many came and the devices' serials. This amends ADR-0023, where only a scan at the shelf booked a line.

## Consequences

- A thing found by its label shows every place around it, so the cabinet is found from the power supply.
- Moving a PC moves its power supply. Nothing has to be re-scanned.
- Rooms and buildings are DigitalHome.Cloud's. They will sit above the cabinet, through the same `storedIn` once the two are linked.

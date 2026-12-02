# ADR-0034: A general lab is another organisation, with its own categories

Status: **Accepted** · Amends [ADR-0019](0019-article-categories-in-two-levels.md) and [ADR-0031](0031-datasheets-from-a-template-per-category.md)

## Context

The stock was made for an electronics lab. A maker also keeps a general lab:
plumbing, woodwork, the house's electrical installation. Its parts need the
same features (articles, boxes, units, intake, labels, the edge and the
chat), but mixing pipe fittings with sensors in one catalogue makes both
harder to use.

## Decision

**A general lab is a second organisation.** The stock already belongs to an
organisation and a person in two switches between them on Materials. Nothing
in the stock changes.

**An organisation is an electronics lab or a general lab.** `Tenant.lab` is
`electronics` (also when absent, as every organisation was before) or
`general`. Operators choose it when they create one; its admins can change it.

**Each top category says which lab it is in** (`m5:lab` in the ontology):

| Lab | Top categories |
|---|---|
| electronics | controllers, peripherals, robots, sensors, actuators, power, communication, media, components, cables, chassis |
| general | installation (electrical), plumbing, woodwork |
| both | mechanical, tools, consumables, other |

Materials and the article form offer only the lab's categories. The cloud
refuses an article saved or proposed in the other lab's category, from the
site, a chat or an edge, with the reason. claude.ai's `catalogue` lists only
the organisation's.

**New categories and templates** (ADR-0031):
- installation: protection, switches and sockets, boxes and conduits,
  boards, wire. It asks the rated current, poles, mounting, IP rating,
  tripping curve, RCD type and sensitivity.
- plumbing: pipes, fittings, valves, seals, fixtures, drainage. It asks the
  material, the nominal size (DN), thread, joint and maximum pressure.
- woodwork: panels, timber, hardware, finishes. It asks the wood or board,
  thickness and section.

## Consequences

- Each lab's catalogue stays short; a part for the other lab goes to the
  other organisation.
- An article saved before a lab was set keeps its category; only new or
  changed ones are checked.
- Labels and the print queue are a person's, across both (ADR-0035).

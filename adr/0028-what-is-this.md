# ADR-0028: What is this? Photos first, an agent names it

Status: **Accepted** · Amends [ADR-0022](0022-intake-scanned-at-the-shelf.md) and [ADR-0025](0025-claude-ai-reaches-the-stock-as-the-person.md)

## Context

The intake ([ADR-0022](0022-intake-scanned-at-the-shelf.md)) starts with a label and a place: scan the shelf, then the labels of what goes into it. A thing found in a drawer often has neither yet, and the person holding it doesn't know what it is: a power supply with no cable, a board with no name, a sensor from an old kit.

An agent can often tell from a photo: the rating plate, the markings on a chip, the shape. claude.ai and the edge's chat can both look at photos.

## Decision

**"What is this?" is a mode of the scan page,** `/scan/?mode=ask`, on the phone and the PC. On a PC the photos are files, so the page doesn't hand off to the phone.
- **Photos:** up to six, from all sides, and of the rating plate or the markings. At least one is needed.
- **Also:** a note on what the person knows, a count, and where it lies now (optional).
- **No label and no place are needed.**

**It is an intake item with `ask: true` and no code.** It waits in the intake like any other item:
- **claude.ai** has three tools: `whats_this` (the open items, the unnamed first), `look_at_item` (the item with its photos, as images), and `identify_item` (what it is, as a suggestion). The materials function allows a chat `intake`, `intakeGet` and `intakeDescribe` (ADR-0025).
- **The edge's chat** sees the item through the intake tools it already has. Its skill says what an `ask` item is.
- An identification is **only a suggestion**, as an edge's description always was.

**An admin checks it in,** on Materials → Intake or on the edge's page:
- they say where it goes, since the item may have no place;
- the article is found or made, and the stock is received there, as for any intake item;
- **no code is bound,** because there is no label. The site offers to print one, minted and bound to the new unit or article.
- the photos become the article's or the unit's pictures, as before.

## Consequences

- A thing nobody can name gets into the stock in two steps: photos at the drawer, and a check-in at the desk.
- **The model sees the photos.** The MCP server fetches them by the link the materials function signs for the person: https and the organisation's storage only, at most 2 MB each. The server still holds no rights of its own.
- **A wrong identification costs nothing until checked in.** The admin sees the photos beside the suggestion.
- A photo may show what's around the thing. Agents don't keep the photos: the edge caches them locally, and claude.ai sees them only in the chat.

**Amended (2026-11-30):**
- On a PC the camera opens in the page, at its highest resolution (up to 4K), and can switch between cameras. A browser on a computer ignores the phone's `capture` and would open a file dialog.
- "What is this?" photos are kept at 2560 px, sharper than the shelf's 1600, because a rating plate is read off them.
- `look_at_item` sends photos until 4.5 MB of them; it names the rest, to be asked for one at a time.

**Amended (2026-12-01): what is plugged in.** A thing with a USB plug can be
plugged into the edge's computer. The edge reads it from sysfs: its ids, the
maker and name it gives, its serial (a network adapter's MAC when it has none)
and a category guessed from its classes. The Intake tab offers it to fill an
item, and the edge's chat has `usb_devices()`. Hubs and the computer's own
devices are left out. A stick gives its size and model only: the edge never
mounts it or lists its files, which are its owner's.

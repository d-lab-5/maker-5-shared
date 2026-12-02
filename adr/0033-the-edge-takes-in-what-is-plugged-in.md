# ADR-0033: The edge's chat takes in what is plugged in over USB

Status: **Accepted** · Amends [ADR-0010](0010-workspaces-take-from-the-stock.md) and [ADR-0022](0022-intake-scanned-at-the-shelf.md)

## Context

A mouse, a phone, a Wi-Fi adapter or a pen tablet says what it is when it is
plugged in: its maker, its model, often its serial (ADR-0028 amended). Taking
it into the stock still went through the site: an article made or found by
hand, a unit received, the datasheet typed in. The edge's chat could read all
of it, but could only propose articles and describe intake items; it could
not make or correct an article, write a datasheet or check anything in.

## Decision

**The edge's chat may write these, each after the person's Confirm:**
- `save_article`: an article made, or one corrected by its number (a-…);
  only the fields given change;
- `set_datasheet`: its datasheet values in Turtle, the fields of
  `datasheet_template(category)` with `schema:propertyID`, checked by the
  cloud as on the site;
- `set_datasheet_text`: its datasheet as text, in Markdown;
- `usb_intake(port, place, article)`: the device on that port into the stock.

**`usb_intake` uses the intake's own steps.** It finds the article by the
number the person gave or the one `stock()` finds, corrects it if fields are
given, or makes it. Then it opens a "What is this?" item (ADR-0028), noted with
what the device says about itself, and checks it in at once into the place
the person named, as one unit with the device's serial. The movements and the
item are those of anything scanned at a shelf.

**One article per thing.** The chat looks in the stock first: by the number
given, then the maker and model, the part number and the USB id. It updates
what it finds and makes a new article only when there is none.

**The cloud keeps the rule.** The edge API has `article/save`,
`article/sheet`, `article/sheetMd` and `intake/ask`. The writes and the
check-in are taken only while the person who linked the edge is an admin of
the organisation with two-step sign-in, asked of Cognito each time, as for
connectors and check-in (ADR-0029, ADR-0022).

**A person's Confirm is the check-in's person.** ADR-0022 kept check-in to the
page. A confirmed proposal in the edge's chat is the person's act too: they
see what will be made, corrected and received, and where, before it runs.
Checking in an item the phone scanned still happens on the page.

**The site shows each article's number** under its name and in its details,
with a button that copies it, so a person can give it to the chat.

## Consequences

- A device goes from the desk into the stock in one conversation: plug it in,
  confirm the table, say where it goes.
- An article an admin's edge made or corrected is logged as `edge:<id>`, with
  the intake item beside the unit.
- An edge linked by someone who is not an admin can still describe, but the
  cloud refuses its writes, with the reason.
- The chat can write a datasheet wrongly as fast as a person can. It is told to
  write only what the device, its label or the maker says, and to say which is
  which in the text.

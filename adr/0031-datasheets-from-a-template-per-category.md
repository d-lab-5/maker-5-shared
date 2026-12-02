# ADR-0031: Datasheets are filled from a template per category

Status: **Accepted** · Amends [ADR-0026](0026-an-articles-datasheet-in-turtle.md)

## Context

An article's datasheet is Turtle (ADR-0026): values as `schema:PropertyValue` with a name, a value and a UN/CEFACT unit. People wrote the Turtle by hand or accepted one that claude.ai proposed. Each wrote its own names: "Output voltage", "Ausgangsspannung", "Vout". Two power supplies could not be compared, and a person had to know Turtle to fill one in.

The stock is sorted into categories of two levels (ADR-0019). What matters about a part depends on its category: a power supply has an output voltage and current, a battery a size, chemistry and capacity, a memory card a capacity and speed class.

DigitalHome.Cloud describes equipment with REC and Brick. Brick defines some of the same things as entity properties: rated input and output voltage, current and power, AC or DC, luminous flux, colour temperature.

## Decision

**A characteristic says what a value means.** `m5:Characteristic`, a SKOS concept in `m5:Characteristics` (`tbox/maker-5-datasheets.ttl`), has:
- labels in en, de and fr;
- its unit, as a UN/CEFACT code (`m5:unitCode`), or as text where UN/CEFACT has none (`m5:unitText`, MB/s);
- its kind (`m5:valueKind`): number, range, text, choice or yes/no;
- for a choice, where the choices come from (`m5:choicesFrom`): a scheme, such as battery chemistries, or a collection, such as the battery sizes of the connectors (ADR-0029);
- where Brick defines the same, `skos:exactMatch` its entity property (`brick:ratedVoltageOutput`), or `skos:closeMatch` where it is near (a battery's nominal voltage).

**A template names what a category asks for.** `m5:SheetTemplate` with `m5:forCategory` and `m5:asks`, an ordered list of characteristics.
- An article's form is every article's template (dimensions, weight, operating temperature), then its top category's, then its subcategory's, each characteristic once.
- The first templates cover power supplies, converters and batteries, storage, microcontrollers and single-board computers, sensors, motors, servos and relays, lights, displays, passives, cables, filament, fans (frame size, airflow, noise, IP class after IEC 60529, bearing, PWM), switch actuators and smart plugs (channels, contact rating, maximum load, radio, power metering), and networking (Wi-Fi standard and bands, speed, Ethernet ports, chipset, Linux without an extra driver). The other categories have the general fields, and their top category's where there is one.

**A value names its characteristic.** It stays a `schema:PropertyValue`, and carries `schema:propertyID` with the characteristic's IRI. Its unit is the characteristic's; the server refuses another. Values without one stay as they are: older datasheets, and values no template asks for.

**People fill a form; agents read the same template.**
- The article's datasheet section opens **Fill in (form)**: the template's fields, each with its unit and its choices, then the other values.
- Saving writes the Turtle and sends it through the same check as Turtle typed by hand.
- A battery's size is also set as its connector, as a plug, so a holder and its cells pass the fit check.
- claude.ai reads the template with the tool `datasheet_template` and proposes with `propertyID`. The skill shows the person the same fields first.

**The lists are generated.** `sync-ontology.mjs` writes the characteristics and templates for the Lambdas and the site, as it does the categories and connectors. The shared inventory module (ADR-0030) merges a template and checks the units from its profile, so DigitalHome.Cloud can bring its own.

## Consequences

- Datasheets of one category compare field by field, in any language: the name shown is the characteristic's in the reader's language.
- An agent finds "every 5 V supply above 2 A" by `propertyID` and unit, without guessing names.
- Where Brick has a property, a value can be exported to DigitalHome.Cloud's graph as that property.
- A new characteristic or template is a change to the ontology, in its source, then synced to the docs, the edge and the generated lists. The ontology tests check that every template names real characteristics and categories, that each characteristic is whole, and, given a copy of Brick, that every match is a Brick entity property.
- A new unit is added to the value shape, the module's labels and the site's list together.

**Amended (2026-12-01): PC peripherals.** A top category, peripherals, holds
mice, keyboards, pen tablets, webcams, headsets, USB hubs and docks, printers
and scanners, and game controllers; monitors stay in media/displays. Its
template asks for the connection (wired, a 2.4 GHz receiver, Bluetooth), the
interface, the USB id (vendor:product), the batteries it takes and whether
Linux runs it without an extra driver. Each subcategory adds its own: sensor
resolution (dpi) and buttons, keyboard layout and keypad, active area and
pressure levels, frame rate, ports and Power Delivery, print technology.

**The batteries a device takes are its holder, a socket.** Saving
`battery-holder` sets that cell size on the article as a socket, where a
cell's size and a bulb's base stay plugs: a mouse that takes AA cells then
fits the AA cells in the stock.

The generator of `maker-5-datasheets.ttl` is kept beside it, in
`packages/ontology/scripts/datasheets.py`.

# ADR-0036: The label designer and its symbol library

Status: **Accepted**

## Context

Besides the stock's QR labels, a maker labels other things: a fuse board,
sockets, a drawer of Christmas decorations, a massage room's door. That
needs a free label: any size, text, symbols and an optional QR code, kept to
print again.

We looked for existing practice first:
- **NF C 15-100 symbols.** No open set exists; the norm doesn't prescribe
  drawings, and the IEC 60617 database is paid. QElectroTech's French plan
  symbols are CC BY 3.0, which needs credit outside a diagram. DigitalHome.Cloud
  core already has 47 NF C 15-100 / IEC 60617 installation symbols of its
  own, in mm, under MIT.
- **Icons for scenes.** Tabler Icons (MIT, about 6,900 outline icons with
  tags) has Christmas, massage, candle, fireplace-like flame, home and
  workshop icons, in one stroke style that prints well. OpenMoji (CC BY-SA)
  and game-icons (CC BY) need credit; we leave them out.
- **Label editors.** gLabels keeps label sizes as data (sheet, label size,
  pitch); Fabric.js and Konva are canvas editors. A label holds a few dozen
  objects, so plain SVG in mm is enough and prints at exactly its size.

## Decision

**A Labels page in maker5.cloud**, not a separate app: same sign-in, the
same queue (ADR-0035), the same QR codes.

**A label is data.** A frame (width, height, corner radius in mm) and up to
80 elements: text (size, bold, alignment, rotation), symbol (its id, size,
rotation), QR code (a link or text, or a new Maker-5 code from one of the
person's organisations), line and frame. The `labels` function checks every
field and its range. No SVG or HTML is stored; the site draws the SVG.

**The designer** shows the label 1:1 in mm with zoom, a 1 cm grid with 1 mm
lines, drag with 1 mm snap (5 mm with Shift), arrow keys, undo and redo,
and a properties panel. Size presets are the sticker papers we use and a
few common sizes; any size is allowed.

**Folders** ("virtual boxes") keep a person's labels: make, rename, delete
an empty one; a label can be duplicated, moved and queued, or a whole folder
at once.

**The symbol library** has categories with subcategories, names in en, de
and fr, and a search in any language:
- **Electrical installation (NF C 15-100)**: protection, switches and
  controls, sockets and outlets, lighting, appliances, metering, earthing.
  These are DigitalHome.Cloud core's 47 symbols, ported by a script, with
  their IEC 60617 numbers and NF C 15-100 clauses.
- **Electrical installation, friendly icons**: a favicon-style twin for
  each of the 47 symbols above, with the same names and subcategories.
  The technical symbol suits a fuse board or a plan; the friendly icon
  suits a label people read at a glance. The editor swaps one for the
  other. These are Tabler icons.
- **Scenes**: Christmas, Easter and spring, Halloween and carnival,
  celebration, wellness and massage, cozy, home, kitchen and pantry,
  garden, children and toys, storage and household, workshop, water and
  sanitary, ventilation and air, light and lighting scenes, switches and
  power, household appliances, network and devices, sport, travel and
  outdoors, music and media, animals, health, safety, weather. These are
  286 icons in favicon style: Tabler icons, and where Tabler has none (a
  ventilator, a shower, a soldering iron, an LED strip, fairy lights, a
  spot, a ceiling lamp, an RJ45 socket, oven, hob, kettle, toaster,
  dishwasher) our own drawings in its style.

**Lighting scenes** are named by what the light is for: work (bright),
cozy (dim), reading, movie, dinner, night.

**The editor** duplicates, copies and pastes an element (also onto
another label), and sends it to the front or the back.

The safety signs of ISO 7010 are not copied. Only generic shapes are used:
a warning triangle and a lightning bolt.

**claude.ai** can list folders and symbols, make a label in a folder and
queue labels, after the person's yes. It never changes, deletes or prints a
label.

## Consequences

- Fuse boards, sockets, boxes and decorations get labels from the same
  place as the stock's, and print on the same sheet.
- More symbols are data: add them to the port or the scene list and rebuild.
- The symbols' licences are MIT and they are credited in the sources. The
  site shows the source of each category in the picker.

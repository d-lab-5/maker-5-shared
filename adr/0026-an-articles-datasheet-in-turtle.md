# ADR-0026: An article's datasheet, kept as Turtle

Status: **Accepted** · Amends [ADR-0025](0025-claude-ai-reaches-the-stock-as-the-person.md)

## Context

An article had one field for its datasheet: a link to the maker's PDF. A person can read that PDF. An agent mostly can't:
- claude.ai can't always open it;
- the edge's chat would read the whole PDF to find one voltage.

What a part *is* (its ratings, connectors and pins) belongs with the article, in a form both can use.

## Decision

**A datasheet is Turtle on the article,** in the ontology's terms:
- `m5:Datasheet`, a `schema:CreativeWork`, linked to its article by `m5:datasheetOf`;
- **values** as `schema:additionalProperty` → `schema:PropertyValue`: `schema:name`, then `schema:value` or `schema:minValue`/`schema:maxValue`, and `schema:unitCode` in UN/CEFACT (`VLT`, `AMP`, `WTT`, `MMT`, `GRM` …);
- `m5:interface` as text ("USB-C", "I²C");
- **pins** as `m5:PinSpec` with `m5:pinNumber` and `m5:pinRole`. Not `m5:Pin`, which belongs to a block of a design;
- `schema:url` for the maker's PDF, and `schema:description`.

**An example** (invented):

```turtle
@prefix m5: <https://maker-5.cloud/ontology#> . @prefix schema: <https://schema.org/> .
[] a m5:Datasheet ; schema:url <https://example.org/adapter.pdf> ;
  schema:additionalProperty [ a schema:PropertyValue ; schema:name "Output voltage" ; schema:value 20 ; schema:unitCode "VLT" ] ;
  m5:interface "DC barrel 5.5 × 2.5 mm" .
```

**It is checked when it is saved:**
- at most 32 KB of Turtle;
- exactly one `m5:Datasheet`. Its subject becomes the article's own IRI, and `m5:datasheetOf` points at the article. A datasheet pasted or proposed for one article can't describe another, or anything else;
- the SHACL shape `m5sh:DatasheetShape`, with the same validator as the graphs. It bounds the counts and lengths, and allows only the units the site knows.

**Who writes it:**
- **an admin** saves it, as Turtle, on the site (with two-step sign-in). Saving it empty removes it;
- **anyone in the organisation, and claude.ai,** proposes one. It waits on the article until an admin accepts or drops it, and replaces nothing before.

**People see a table:** the values with their units, the interfaces, the pins by number, and the maker's PDF. They can download the `.ttl`.

**Agents read the Turtle:** the `article` read returns `sheet.ttl` and `sheet.view`, the same as a table. claude.ai gets the tool `propose_datasheet`, and `proposeDatasheet` joins the chat's operations (ADR-0025). Its skill says to take every value from the maker's page or the shop's, never to invent one, and to show the table before proposing.

## Consequences

- An agent answers "which adapter gives 20 V?" from the stock, not from a PDF.
- **The facts are the organisation's,** checked by a person. A proposal from a mail or a product page counts only once accepted.
- **The datasheet link stays,** for the PDF. A datasheet's `schema:url` may point at the same PDF.
- **A new unit needs a release:** a unit outside the list is refused. Add its UN/CEFACT code to the shape and to the site's labels together.
- **The edge** reads the datasheet through the `article` read it already uses. Only the ontology copy changes there.

**Amended (2026-12-01):**
- **The datasheet as text:** beside the Turtle, an admin may write it in Markdown (`sheetMd`, up to 20,000 characters), with a preview, for what a table does not hold: notes, wiring, a pin table copied from the maker. The site reads it with its own small renderer that builds elements, never HTML from the text, and links only http(s). Agents read it in `article`; the Turtle stays the source for values.
- **The datasheet as a PDF:** uploaded on the site into the organisation's document store (ADR-0024), kind `datasheet`, kept once by its content. It is listed in the datasheet section, not under Documents.
- **The brand:** an article has a `distributor` besides its `manufacturer`, for a distributor's own brand. The brand shown in the list is the manufacturer, else the distributor, else nothing. Both fields offer the names already used, and take a new one as typed.
- **Duplicating an article** (a variant: another size of the same part) copies its datasheet, made the new article's own, its text, its PDFs and pictures. It leaves out the units, stock, labels, history, part number and shop numbers, which tell variants apart.
- **Datasheets are filled from a template per category** (ADR-0031): values carry `schema:propertyID`, their characteristic.

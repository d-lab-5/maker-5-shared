# ADR-0037: Articles kept in step with DigitalHome.Cloud

Status: **Accepted**

## Context

A maker who also runs a smart home has the same products in two places: a
switch actuator on the Maker-5 bench and the same switch actuator in the
home's catalogue on DigitalHome.Cloud. Both systems use the shared inventory
module (ADR-0030), but each keeps its own organisation, articles, stock and
labels. Typing the same name, part number and datasheet twice drifts.

## Decision

1. **A switch on the article.** An article gets `sync`. A person switches it
   on in either system, and from then on its descriptive fields are kept the
   same both ways: name, category, maker, distributor, part number,
   datasheet, the Markdown sheet and shop numbers (`SYNC_FIELDS`).
2. **Each keeps its own.** Stock, units, boxes, photos, files and labels are
   never synced. Each article keeps its own id and its own codes: a Maker-5
   label opens Maker-5, a DigitalHome.Cloud label opens DigitalHome.Cloud.
   The twin's id and link are kept on the article (`twin`).
3. **The same product, the same device.** Two articles are the same product
   when they have the same brand and part number. A unit is the same device
   when its article is the same product and it has the same serial number.
4. **DigitalHome.Cloud links like an edge.** An admin of a DigitalHome.Cloud
   organisation links it to a Maker-5 organisation with the device flow
   (RFC 8628), approved by a Maker-5 admin with two-step sign-in. The cloud
   then reads `materials/sync/list` and writes `sync/apply` and `sync/mark`
   every 15 minutes and on demand. Writing needs the linking person to still
   be an admin, as `article/save` does.
5. **The later change wins.** Each side remembers when it was last the same
   as its twin. Whichever changed later is kept; the other side takes it on
   the next run.

## Consequences

- Nothing is deleted by the sync. Switching `sync` off stops it; the two
  articles stay as they are.
- A category the other side does not know keeps the local one.
- The token the link gives is the cloud's, kept in its secrets store, and
  revoking the edge in Maker-5 ends the sync.

## Related

ADR-0030 (the shared module), ADR-0025 (the MCP server); darkfactory ADR 0023
in DigitalHome.Cloud.

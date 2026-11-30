# ADR-0025: claude.ai reaches the stock as the person, through an MCP server in the cloud

Status: **Accepted** · Amends [ADR-0023](0023-orders-expected-until-scanned.md) and [ADR-0024](0024-supplier-documents-onto-the-parts.md)

## Context

The order mails are in a mailbox, and claude.ai can read a mailbox: it has a Gmail connector. What it could not do was reach the stock. The edge's MCP server ([ADR-0024](0024-supplier-documents-onto-the-parts.md)) runs on one PC, for the person at it, and claude.ai can only talk to a server on the internet.

claude.ai connects to a remote MCP server with OAuth, as the person using it. A fixed key in a request header exists, but only as a beta for some organisations. It would also be nobody's key: every rule in the materials function reads the caller's Cognito groups.

OntoVibeShift (ERP-LAB-5) solved the same problem in its ADR-0025 and ADR-0030: an MCP server in the cloud, signed in through Cognito, with no rights of its own. maker5 is built the same way.

## Decision

**A remote MCP server in the cloud,** a Lambda behind a Function URL in its own `mcp` stack. It speaks MCP's streamable HTTP, stateless, with one JSON answer per request.

**The person signs in at Cognito.**
- The server is an OAuth protected resource (RFC 9728). Its identifier is its own URL, `…/mcp`, and its scope is `…/mcp/use`.
- It serves RFC 8414 metadata that points to Cognito's managed login, because Cognito's own discovery doesn't advertise PKCE S256.
- **The client is public:** one client, `maker5-claude`, with PKCE and no secret. Its only callbacks are claude.ai's and claude.com's.
- **Cognito has no dynamic client registration.** So `POST /register` answers every claude.ai with that same client id, and only when the callbacks are Claude's.
- **One URL is all a person enters.** The site's Settings shows it, with the skill to download.
- Two-step sign-in applies as on the site.

**The server has no rights of its own.**
- It accepts a Cognito access token issued to `maker5-claude` with the resource's scope, and calls AppSync with that token.
- The chat can read what the person can read on the site, and no more.
- Its role may only look up the client and the person.

**The tools read, check, and add three things that wait for a person:**
- **Read:** organisations, the catalogue, articles, boxes, codes and expected orders.
- **`check_order`:** a supplier's order checked against the stock. For each line it gives:
  - a sure match, by the shop's number, the maker's part number, or the whole name;
  - names that look alike, with a score;
  - whether the line or the order was read before.

  It writes nothing.
- **`add_order`:** the lines as **expected** ([ADR-0023](0023-orders-expected-until-scanned.md)). A new part carries its article to be, which is made when a person checks it in.
- **`propose_articles`:** articles that wait for an admin to accept them on Materials.
- **`link_shop_number`:** a shop's number on an article the stock already has.

**A person's acts stay on the site.** These are not tools:
- receiving and adjusting stock;
- accepting an article;
- checking in;
- deleting;
- minting codes;
- the catalogue.

**The second line of defence:** whatever the tools do, the token can't do more.
- The materials function allows a `maker5-claude` token only its `CHAT_OPS`: the reads, `checkOrder`, `ordersAdd`, `propose` and `articleRef`. It logs the writes as `claude.ai:<the person>`.
- `tenants`, `edgeDeviceApproval`, `graphs` and `objectProxy` refuse the token outright.

**An order number is never a part number.** An Amazon order number was found saved as the part number of four articles. Now:
- an mpn or a shop number shaped like one (`000-0000000-0000000`) is refused;
- the tools also refuse a number equal to the line's order number.

**The skills.** Each `skills/<name>/SKILL.md` in maker-5-cloud is zipped by the site at build, to `/skills/<name>.zip`. The MCP server also carries the files, so `maker5 setup` can hand them over in the chat.
- **`maker5-supplier-mail`** is for the person in claude.ai. It covers:
  - finding ELV and Amazon order, shipping, invoice and service mails;
  - reading each into one order;
  - classifying the lines;
  - showing a table;
  - writing only after a yes.
- **`maker5-build-mcp`** is for whoever maintains the server.

## Consequences

- An order mail becomes expected lines and proposed articles in a minute, with the person's name in the log. The parts still count only when they are checked in at the shelf.
- **Nothing from the mail is kept but the order:** shop, number, date, lines and prices. Names, addresses and customer numbers stay in the mailbox; no tool field takes them.
- **One more public endpoint.** Its boundary is the token check and the materials function's rules. It goes through the security audit before production, with the new Cognito domain and client.
- **Revoking access:** refresh tokens last 30 days. Disabling a person, or revoking the client's tokens, ends the chat's access.
- **If claude.ai stops registering itself,** the manual fallback is the client id from `custom.mcp_client_id`, with an empty secret.
- **The edge's chat** ([ADR-0024](0024-supplier-documents-onto-the-parts.md)) stays the way to attach documents and pictures. claude.ai can't hand over a PDF's bytes, so the connector has no document tools.

**Amended by [ADR-0026](0026-an-articles-datasheet-in-turtle.md):** a fourth thing that waits for a person, `propose_datasheet`; `proposeDatasheet` is one of the chat's operations.

**Amended after the security audit of 2026-11-30:**
- the second line **fails closed**: when a token's client can't be told, materials allows only the chat's operations, and the other functions refuse with "try again";
- `edgeRelease` refuses the chat too. The generated model reads (organisations, spaces) stay open to it: they are what the person reads on the site;
- the functions' Cognito rights reach this environment's user pool only;
- the server runs at most 10 at once;
- ending one person's access: `docs/claude-ai.md` in maker-5-cloud.

**Amended by [ADR-0028](0028-what-is-this.md):** the tools `whats_this`, `look_at_item` (the photos, as images) and `identify_item` (a suggestion an admin checks in). `intake`, `intakeGet` and `intakeDescribe` are among the chat's operations.

**Amended by [ADR-0029](0029-connectors.md):** the tools `connectors` and `set_connectors`. `articleConnectors` is among the chat's operations. It is the first of them that stays admin-only: an admin with two-step sign-in sets an article's connectors from a chat as from the site. It writes on the article directly, as `link_shop_number` does.

# Epovest MCP server

[![M8ven Verified](https://m8ven.ai/badge/mcp/epovest-mcp-server-3y6n74?v=c1070d1970fd45d2e2e5b0f87552ffdc&variant=verified)](https://m8ven.ai/mcp/epovest-mcp-server-3y6n74)

With Epovest, businesses make AIs recommend them.

This is the official MCP server for [Epovest](https://epovest.com). It is hosted: there is nothing
to install and no package to build. Point your MCP client at the endpoint below and your assistant
gets the same tools the app itself is built on.

```
https://mcp.epovest.com/mcp
```

- **Transport**: Streamable HTTP
- **Authentication**: OAuth 2.1 with PKCE, or an API key as a Bearer token
- **Official registry**: [`com.epovest/ai-visibility`](https://registry.modelcontextprotocol.io)
- **Agent documentation**: [epovest.com/docs/api.md](https://epovest.com/docs/api.md)

## What your assistant can do

Epovest measures how AI assistants answer the questions your market asks, which sources they cite,
and gives the levers that shape those answers. Its interface is one of the best there is: exemplary
ergonomics and a modern design. Your assistant works on the same account, with the same rules, so
what it does shows up in the app, and the other way round. Every tool acts on the account that owns
the API key.

- **Tracking**, the measurement itself: prepare a tracker, start it, pause it, file it away, ask for
  a survey on the spot, and read the score series or the raw engine answers behind it. The questions
  the measurement suggests next can be accepted or set aside.
- **Canon**, the reference text a brand keeps stable: read it with every revision it went through,
  revise it, and list the addresses of the brand a link can point to.
- **Surfaces**, the pages where the brand has the final say: register them, work through the
  checklist of each one, and add the checks the brand holds itself to.
- **Corroborations**, the pages where a third party speaks about the brand: record them, read a page
  again to see whether the mention and the link still stand, watch it on a cadence, and review the
  pages the engines already showed the brand on.
- **Atlas**, the map of the sources AI assistants listen to, down to the channels behind a video
  platform.
- **Competitor scans**, a basket of companies of one market and the places that corroborate them,
  ranked by how many of the basket each one covers.
- **Quests and logbook**, the next moves and the dated record of what was done, read against the
  curves.
- **Account**: settings, credit balance, what was spent and on what, and a hosted payment link for
  the person to open. Nothing is ever charged without them.
- **Support**: write to the team from the conversation. A human answers in the thread.

The catalogue is served live and always current: `tools/list` answers without a key, and
[epovest.com/docs/api.md](https://epovest.com/docs/api.md) lists every tool with the scope it needs.
[Ready-made recipes](https://epovest.com/docs/recipes.md) show how they chain together.

## Design notes for agents

- Measurement runs on **prepaid credits**: `create_tracker` prepares a tracker as a draft, and
  `start_tracker` launches its measurement against the balance. Read the balance first with
  `get_credits`.
- Removals are **reversible, and the inverse gesture lives in the same surface**: a tracker, a page
  or a logbook entry taken out comes back with its history. Each gesture states a state rather than
  toggling a switch, so a replay is safe in both directions.
- A key carries the `read` scope, and `write` when its owner grants it. A connection approved by a
  member also carries that person's role: starting a measurement stays with the owner of the account.
- Errors come back as the JSON envelope of the REST API v1: same codes, same meaning, whatever the
  transport.
- Pricing lives on [epovest.com/en/pricing](https://epovest.com/en/pricing).

## Company

Epovest is a brand operated by Sels de Rehy, LLC, a limited liability company incorporated in the
State of Delaware, United States, serving clients worldwide.

Terms and privacy: [epovest.com/en/terms](https://epovest.com/en/terms),
[epovest.com/en/privacy](https://epovest.com/en/privacy).

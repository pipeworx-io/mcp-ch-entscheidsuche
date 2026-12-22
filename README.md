# @pipeworx/ch-entscheidsuche

Swiss court decisions, federal and cantonal, searched live through Entscheidsuche.

Part of [Pipeworx](https://pipeworx.io) — an MCP gateway connecting AI agents to 5960+ live data sources. This is an independent, unofficial integration — not affiliated with, endorsed by, or published by the upstream provider.

## Tools

- `ch_entscheidsuche_search(query, canton?, court?, language?, date_from?, date_to?, sort?, limit?, offset?)` -- full-text search. Returns court, date, reference, title, abstract, a text snippet, the link to the original document and the id for `ch_entscheidsuche_get`.
- `ch_entscheidsuche_get(id, max_chars?, offset?)` -- one decision: metadata, extracted text (paged) and the original document link.
- `ch_entscheidsuche_courts(canton?, limit?)` -- covered courts with codes and decision counts (`CH` = federal).

## Auth

Keyless.

## Data source and terms

Entscheidsuche, the Swiss non-profit court-decision search: federal and cantonal decisions, read live per request from its public search; nothing is stored here. Every result carries a source line naming Entscheidsuche.

> Licence notice, from the publisher's API document: "You are free to use the API and the cases in any way you want. However, we ask you to be kind to our server and not to generate too much load. It would like to ask you to mention entscheidsuche.ch as your source and support entscheidsuche.ch with a donation if you use the API commercially -- however this is not a legal requirement."

Things to know:

- Decisions are in the language decided (German, French or Italian); query in it.
- Search results page up to 10000 hits; narrow with canton, court or dates beyond that.
- Dates are the decision date where the court gives one, otherwise the publication date.

## Quick Start

Add to your MCP client (Claude Desktop, Cursor, Windsurf, etc.):

```json
{
  "mcpServers": {
    "ch-entscheidsuche": {
      "url": "https://gateway.pipeworx.io/ch-entscheidsuche/mcp"
    }
  }
}
```

### What this endpoint actually serves

`tools/list` at `https://gateway.pipeworx.io/ch-entscheidsuche/mcp` returns the tools in the table
above **plus five Pipeworx tools**: `ask_pipeworx`, `discover_tools`, `ask_pipeworx_grounded`, `company_register_search` and `company_facts`.
`ask_pipeworx` answers a question this pack does not cover by routing across the
whole catalog, without adding a second MCP server.

Add an option to the same URL:

- `https://gateway.pipeworx.io/ch-entscheidsuche/mcp?meta=1` lists this pack's tools plus **up to 49 shared Pipeworx tools** (49 when this README was
generated; a connection without an account lists fewer, and its own `tools/list` is the
exact answer on any given day).
- `https://gateway.pipeworx.io/ch-entscheidsuche/mcp?meta=0` lists this pack's tools alone.

Or connect to the full Pipeworx gateway to get every pack's tools listed
directly, instead of just this one's:

```json
{
  "mcpServers": {
    "pipeworx": {
      "url": "https://gateway.pipeworx.io/mcp"
    }
  }
}
```

Both URLs reach the same gateway and the same 5960+ data sources. The
only difference is which pack's tools are listed **directly**; `ask_pipeworx`
reaches all of them from either one (it is not listed on a `?meta=0` connection).

## No MCP client? Call it over HTTP

```bash
curl -X POST https://gateway.pipeworx.io/v1/tools/ch_entscheidsuche_search \
  -H 'Content-Type: application/json' \
  -d '{"query":"Mietrecht Kündigung","limit":3}'
```

No account needed for the first calls. Inspect any tool: `GET https://gateway.pipeworx.io/v1/tools/ch_entscheidsuche_search`. Find one: `POST https://gateway.pipeworx.io/v1/tools/search_packs` with `{"query":"..."}`.

## Run it from npm

`@pipeworx/mcp-ch-entscheidsuche` is a local stdio bridge to the Pipeworx gateway: your MCP client
starts it with `npx`, and it forwards every call to the same
`https://gateway.pipeworx.io/ch-entscheidsuche/mcp` endpoint shown above. It needs network access;
there is no offline mode.

```json
{
  "mcpServers": {
    "ch-entscheidsuche": {
      "command": "npx",
      "args": ["-y", "@pipeworx/mcp-ch-entscheidsuche"]
    }
  }
}
```

Without a key it calls anonymously, capped at 50 calls a day. A free account
raises that to 200 a day: get a key at https://pipeworx.io/signup and add
`"env": { "PIPEWORX_API_KEY": "<your key>" }` to the server entry.
The key is sent as a Bearer token, the same way a hosted connection sends it,
so calls are metered and billed exactly as they are there.

It lists **only** this pack's tools by default. Set `PIPEWORX_META_TOOLS=1` to
also list `ask_pipeworx` and the other gateway-wide tools.

Behind an HTTPS proxy: Node's built-in `fetch` does not read `HTTPS_PROXY` by
default. Newer Node releases honour it when `NODE_USE_ENV_PROXY=1` is set; check
your Node version's documentation.

## Using with ask_pipeworx

Instead of calling tools directly, you can ask questions in plain English —
this works on the pack endpoint above as well as on the full gateway:

```
ask_pipeworx({ question: "your question about Ch Entscheidsuche data" })
```

The gateway picks the right tool and fills the arguments automatically.

## More

- [Docs and guides](https://pipeworx.io/docs)
- [pipeworx.io](https://pipeworx.io)

## License

MIT

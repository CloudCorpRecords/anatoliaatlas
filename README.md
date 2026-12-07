# anatoliaatlas

Public heritage places, regional dishes and a coastal atlas: search, nearby and fetch. anatoliaatlas is a local forwarding client for the hosted MCP service at kahvetabela.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`search_places`** — Search Kahve Tabela public heritage places.
- **`get_place`** — Fetch one Kahve Tabela public heritage place by id. Required: `id`.
- **`nearby_places`** — Return nearby public heritage places for a coordinate. Required: `lat`, `lon`.
- **`get_page_markdown`** — Render a supported public Kahve Tabela path as compact markdown. Required: `path`.
- **`search_dishes`** — Search Yöre Sofrası public regional-food records.
- **`get_dish`** — Fetch one Yöre Sofrası dish by slug. Required: `slug`.
- **`search_mavi_koy`** — Search Mavi Koy public coastal atlas entries.
- **`get_mavi_koy_place`** — Fetch one Mavi Koy coastal atlas entry by slug. Required: `slug`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/anatoliaatlas mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "anatoliaatlas": {
      "command": "npx",
      "args": ["-y", "@reneturcios/anatoliaatlas", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/anatoliaatlas
docker run --rm ghcr.io/cloudcorprecords/anatoliaatlas search_places '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
anatoliaatlas search_places '{}'
anatoliaatlas get_place '{"id":"test id"}'
anatoliaatlas --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `ANATOLIAATLAS_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://kahvetabela.com/api/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so anatoliaatlas sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `anatoliaatlas error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 8 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.

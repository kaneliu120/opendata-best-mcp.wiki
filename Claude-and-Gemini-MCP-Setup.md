# Claude and Gemini MCP setup

The OpenData Shop server is a remote MCP server at `https://ai.opendata.best/mcp` (Streamable HTTP, stateless, protocol versions 2025-06-18 and 2026-07-28). Clients with OAuth 2.1 support sign in through shop.opendata.best on first use, so no key needs to be copied. An `odk_` API key from [https://shop.opendata.best/pages/account/ai](https://shop.opendata.best/pages/account/ai) works everywhere else, sent as `Authorization: Bearer odk_...` or `x-api-key: odk_...`.

To browse the catalog first without an account, add `https://ai.opendata.best/public/mcp` instead: it answers `search_sources` and `describe_source` for free.

### Claude

**Claude.ai and Claude Desktop** (custom connector, OAuth, no key handling):

1. Open **Settings → Connectors → Add custom connector**.
2. Name: `OpenData Shop`. Remote MCP server URL: `https://ai.opendata.best/mcp`.
3. The first tool call opens a browser window on shop.opendata.best; sign in (or create the account) and approve access.

**Claude Code**:

```bash
claude mcp add --transport http opendata-best https://ai.opendata.best/mcp
# then run /mcp in Claude Code and choose Authenticate

# or with an API key from https://shop.opendata.best/pages/account/ai
claude mcp add --transport http opendata-best https://ai.opendata.best/mcp \
  --header "Authorization: Bearer odk_YOUR_KEY"
```

Claude Code can also install the plugin with the skill: `claude plugin marketplace add kaneliu120/opendata-best-mcp`, then `claude plugin install opendata-best@opendata-best`.

### Gemini CLI

```bash
gemini mcp add --transport http opendata-best https://ai.opendata.best/mcp
# then run /mcp auth opendata-best in Gemini CLI and approve access

# or with an API key
gemini mcp add --transport http --header "Authorization: Bearer odk_YOUR_KEY" opendata-best https://ai.opendata.best/mcp

# or install the extension (server + context file)
gemini extensions install https://github.com/kaneliu120/opendata-best-mcp
```

The equivalent `~/.gemini/settings.json` entry:

```json
{
  "mcpServers": {
    "opendata-best": {
      "httpUrl": "https://ai.opendata.best/mcp",
      "headers": { "Authorization": "Bearer odk_YOUR_KEY" }
    }
  }
}
```

Official guides on the shop: [Claude](https://shop.opendata.best/pages/ai#ai-client-claude) · [Gemini](https://shop.opendata.best/pages/ai#ai-client-gemini).

## Tools

| Tool | What it does | Billing |
|---|---|---|
| `search_sources` | Search the catalog of data sources by keyword and category. | Free |
| `describe_source` | Endpoints, input schema, example call, price per row and row limits of one source. | Free |
| `run_extraction` | Start a collection job on one endpoint and wait for it; long jobs return a `jobId`. | Per delivered row |
| `get_job_results` | Read more rows of a job. Re-reading rows already delivered is free. | Per newly delivered row |
| `get_account_usage` | Wallet balance, held amount and rows delivered in the last 24 hours. | Free |

The assistant follows a search → describe → run workflow: find a source, read its input schema and price, then run a small extraction (a row cap of 5–20 is a good first call).

## Prompts to try

- "Use opendata-best: which data sources are available for real estate?"
- "Search Indeed for data engineer jobs in Berlin, 5 rows, and put them in a table."
- "Compare hotel prices in Bangkok for next weekend across two travel sources."
- "Find 10 dentists in Chicago on Google Maps with phone, website and rating."
- "List the 20 cheapest coffee grinders on Amazon US with price and rating."

## Specialized endpoints

| Endpoint | Content |
|---|---|
| `POST /pack/{vertical}/mcp` | Concrete tools of one vertical (`ecommerce`, `travel`, `jobs`, `food`, `events`, `business`, `data`, `social`, ...); `GET https://ai.opendata.best/packs` lists them |
| `POST /s/{site}/mcp` | Concrete tools of a single source, for example `/s/google-maps-scraper/mcp` |
| `POST /public/mcp` | The generic tools restricted to the catalog, free and without an account |

## Billing and limits

- $0.005 per delivered row by default; each source shows its own price in `describe_source`.
- When a job starts, `rows × unit price` is held in the wallet; only delivered rows are captured and the rest is released.
- Never charged: zero-row results, collection failures, upstream timeouts and re-reading delivered rows.
- Safety limits: at most 3 concurrent jobs and 2,000 delivered or reserved rows per account per 24 hours.

Need a whole file instead of rows in a chat? See [Spreadsheet shop vs MCP vs x402](Spreadsheet-Shop-vs-MCP-vs-x402).

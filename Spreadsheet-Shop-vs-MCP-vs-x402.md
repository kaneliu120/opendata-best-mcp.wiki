# Spreadsheet shop vs MCP vs x402

OpenData Shop sells the same public web data through three channels. They share the collectors, the one-row-one-entity rule and per-row billing; they differ in who calls them and how payment works.

| | OpenData Shop spreadsheet | Remote MCP server | x402 REST and MCP |
|---|---|---|---|
| Who it is for | Anyone who wants a file: sales, research, operations | AI assistants and agents (Claude, Gemini CLI) | Agents and scripts that pay per call without an account |
| Entry point | [https://shop.opendata.best](https://shop.opendata.best) | `https://ai.opendata.best/mcp` | `https://x402.opendata.best` |
| Sources | [Live catalog](https://shop.opendata.best/collections/all), 10 collections | [Live source list](https://ai.opendata.best/packs) | [Live route list](https://x402.opendata.best/.well-known/x402) |
| Account | Shop account, one-time checkout | OAuth 2.1 sign-in or `odk_` API key | None; each call is paid in USDC |
| Price | the first 1,000 rows cost $5.00 per 1,000 and additional rows $3.00 per 1,000, with a $1.00 minimum; the product page shows the exact price before you pay | $0.005 per delivered row by default, from a prepaid wallet | $0.002–$0.005 per delivered row |
| Delivery | CSV or Excel, usually within 24–48 hours of payment | Rows returned to the assistant within the call, longer jobs continue with `get_job_results` | Rows in the HTTP response |
| Size per request | 1 to 20,000 rows depending on the product | Typically 10–20 rows per call, paginated | Up to the route's row limit per call |
| Not charged | Missing rows are credited to the account balance ([refund policy](https://shop.opendata.best/pages/refund)) | Zero-row results, failures, timeouts, re-reads | 0-row (404), invalid input (422), upstream error (502), timeout (504) |

## When to use which

- **OpenData Shop** when a person needs a file: a lead list for a city and trade, a price snapshot of a marketplace, all rentals in a district. Up to 20,000 rows per order, delivered as CSV or Excel, with a free sample table on every product page. Browse by category: [Real estate](https://shop.opendata.best/collections/real-estate), [E-commerce](https://shop.opendata.best/collections/ecommerce), [Social media & ads](https://shop.opendata.best/collections/social-ads), [Food delivery](https://shop.opendata.best/collections/food-delivery), [Travel](https://shop.opendata.best/collections/travel), [Local business](https://shop.opendata.best/collections/local-business), [B2B & suppliers](https://shop.opendata.best/collections/b2b), [Jobs & talent](https://shop.opendata.best/collections/jobs), [Events & tickets](https://shop.opendata.best/collections/events), [Apps & developers](https://shop.opendata.best/collections/apps-developers).
- **Remote MCP server** when an AI assistant should fetch fresh rows inside a conversation or an agent workflow. See [Claude and Gemini MCP setup](Claude-and-Gemini-MCP-Setup).
- **x402** when an autonomous agent or script must pay per call without creating an account. An unpaid request returns `402 Payment Required` with a price quote; the client signs the payment and resends the request. See the [x402 data APIs article](https://kaneliu120.github.io/wiki/x402-data-apis/).

Automation platforms (n8n, Make, Clay) run the same collectors as Apify Actors with a spend cap; see [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors).

## Where each dataset is documented

Every public collector in the catalog has a specification page at `https://kaneliu120.github.io/datasets/<site>/` with all input parameters, all output fields, a sample preview, pricing and FAQ. The category pages in this wiki link each shop product to its specification page.

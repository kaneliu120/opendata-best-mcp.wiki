# OpenData Shop MCP wiki

OpenData Shop collects structured rows from public web sources on demand: product prices, marketplace listings, property listings, hotel rates, job postings, restaurant menus, event tickets, business directories, app stores and supplier directories. One row is one entity, and every channel bills per delivered row.

This wiki documents the remote MCP server `https://ai.opendata.best/mcp` (for Claude, Gemini CLI and other MCP clients) and maps the **public Apify Actors and Workers** (including the **ready-made spreadsheet datasets** sold on [OpenData Shop](https://shop.opendata.best)) across **11 catalog categories**, with a link for every channel each one is published on.

## Quick facts

| | |
|---|---|
| Remote MCP server | `https://ai.opendata.best/mcp` (Streamable HTTP, stateless) |
| Free catalog endpoint | `https://ai.opendata.best/public/mcp` (no account) |
| Sign-in | OAuth 2.1 through shop.opendata.best, or an `odk_` API key |
| MCP coverage | [Live source list](https://ai.opendata.best/packs), $0.005 per delivered row by default |
| Spreadsheet datasets | CSV/Excel products on [shop.opendata.best](https://shop.opendata.best) ([live catalog](https://shop.opendata.best/collections/all)) |
| Public collectors with specification pages | [https://kaneliu120.github.io/datasets/](https://kaneliu120.github.io/datasets/) |
| Public sample previews | [Hugging Face: kane120/opendata-best-public-samples](https://huggingface.co/datasets/kane120/opendata-best-public-samples) (source-site terms, not an open license) |
| Open-source clients | MIT-licensed client and node packages: [opendata-best-mcp](https://github.com/kaneliu120/opendata-best-mcp), [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors), [pi-opendata-mcp](https://github.com/kaneliu120/pi-opendata-mcp), [dify-plugin-opendata-best](https://github.com/kaneliu120/dify-plugin-opendata-best), [opendata-best-action](https://github.com/kaneliu120/opendata-best-action), [opendata-postman-collection](https://github.com/kaneliu120/opendata-postman-collection) |
| Contact | kane@opendata.best |

## Actors, Workers and channels

Public Actors and Workers on [Apify Store](https://apify.com/lentic_clockss) (most with an [OpenData Shop](https://shop.opendata.best/collections/all) dataset, plus `email-risk-validator`, `phone-number-intelligence` and `stealth-web`) · RapidAPI APIs · [API.market APIs](https://api.market/store/opendata-best) · [MCP sources](https://ai.opendata.best/packs) · [x402 sources](https://x402.opendata.best/.well-known/x402) · APIHub gateways · npm packages. The linked pages show the current lists; the tables below were checked on 2026-11-30

- [All Apify Actors and Workers](All-Apify-Actors-and-Workers): every Actor and Worker by category with Shop, Apify, RapidAPI, API.market, MCP, x402, APIHub, Actor wiki and specification links.
- [API publishing channels](API-Publishing-Channels): the 8 channels, how MCP, x402, API.market and APIHub endpoints are formed, and per-channel lists.
- Main pages: [Apify Store](https://apify.com/lentic_clockss) · [API.market store](https://api.market/store/opendata-best) · [Actor wiki directory](https://kaneliu120.github.io/wiki/apify-actors/)

## Start here

- [Claude and Gemini MCP setup](Claude-and-Gemini-MCP-Setup): connect Claude.ai, Claude Desktop, Claude Code or Gemini CLI in two minutes.
- [Spreadsheet shop vs MCP vs x402](Spreadsheet-Shop-vs-MCP-vs-x402): which channel fits which job, with prices.
- [FAQ](FAQ): sourcing, billing, limits and support.

## Dataset categories

Each category page lists every Actor and Worker in it with its order link, free sample CSV, key fields and clickable links for every channel (Shop, Apify, RapidAPI, API.market, MCP OpenAPI, x402 OpenAPI, APIHub OpenAPI, Actor wiki and specification).

| Category | Sources | Shop collection | Specification index |
|---|---|---|---|
| [Real estate](Real-Estate-Datasets) | 31 | [real-estate](https://shop.opendata.best/collections/real-estate) | [https://kaneliu120.github.io/datasets/real-estate/](https://kaneliu120.github.io/datasets/real-estate/) |
| [E-commerce](E-commerce-Datasets) | 23 | [ecommerce](https://shop.opendata.best/collections/ecommerce) | [https://kaneliu120.github.io/datasets/ecommerce/](https://kaneliu120.github.io/datasets/ecommerce/) |
| [Social media & ads](Social-Media-and-Ads-Datasets) | 12 | [social-ads](https://shop.opendata.best/collections/social-ads) | [https://kaneliu120.github.io/datasets/social-ads/](https://kaneliu120.github.io/datasets/social-ads/) |
| [Food delivery](Food-Delivery-Datasets) | 11 | [food-delivery](https://shop.opendata.best/collections/food-delivery) | [https://kaneliu120.github.io/datasets/food-delivery/](https://kaneliu120.github.io/datasets/food-delivery/) |
| [Travel](Travel-Datasets) | 10 | [travel](https://shop.opendata.best/collections/travel) | [https://kaneliu120.github.io/datasets/travel/](https://kaneliu120.github.io/datasets/travel/) |
| [Local business](Local-Business-Datasets) | 9 | [local-business](https://shop.opendata.best/collections/local-business) | [https://kaneliu120.github.io/datasets/local-business/](https://kaneliu120.github.io/datasets/local-business/) |
| [B2B & suppliers](B2B-and-Supplier-Datasets) | 9 | [b2b](https://shop.opendata.best/collections/b2b) | [https://kaneliu120.github.io/datasets/b2b/](https://kaneliu120.github.io/datasets/b2b/) |
| [Jobs & talent](Jobs-and-Talent-Datasets) | 8 | [jobs](https://shop.opendata.best/collections/jobs) | [https://kaneliu120.github.io/datasets/jobs/](https://kaneliu120.github.io/datasets/jobs/) |
| [Events & tickets](Events-and-Tickets-Datasets) | 7 | [events](https://shop.opendata.best/collections/events) | [https://kaneliu120.github.io/datasets/events/](https://kaneliu120.github.io/datasets/events/) |
| [Apps & developers](Apps-and-Developer-Datasets) | 4 | [apps-developers](https://shop.opendata.best/collections/apps-developers) | [https://kaneliu120.github.io/datasets/apps-developers/](https://kaneliu120.github.io/datasets/apps-developers/) |
| [Data quality & web tools](Data-Quality-and-Web-Tools) | 3 | not sold as spreadsheets | [https://kaneliu120.github.io/datasets/data-tools/](https://kaneliu120.github.io/datasets/data-tools/) |

## Tools exposed by the server

| Tool | What it does | Billing |
|---|---|---|
| `search_sources` | Search the catalog of data sources by keyword and category. | Free |
| `describe_source` | Endpoints, input schema, example call, price per row and row limits of one source. | Free |
| `run_extraction` | Start a collection job on one endpoint and wait for it; long jobs return a `jobId`. | Per delivered row |
| `get_job_results` | Read more rows of a job. Re-reading rows already delivered is free. | Per newly delivered row |
| `get_account_usage` | Wallet balance, held amount and rows delivered in the last 24 hours. | Free |

## Related repositories

| Repository | What it is |
|---|---|
| [opendata-best-mcp](https://github.com/kaneliu120/opendata-best-mcp) | Server documentation, MCP Registry metadata, agent plugin and Gemini CLI extension |
| [n8n-nodes-opendata-actors](https://github.com/kaneliu120/n8n-nodes-opendata-actors) | n8n community nodes plus n8n, Make and Clay templates |
| [opendata-postman-collection](https://github.com/kaneliu120/opendata-postman-collection) | Postman Collection for the MCP and x402 APIs |
| [dify-plugin-opendata-best](https://github.com/kaneliu120/dify-plugin-opendata-best) | Dify plugin |
| [opendata-best-action](https://github.com/kaneliu120/opendata-best-action) | GitHub Action that writes JSON, JSON Lines or CSV |
| [pi-opendata-mcp](https://github.com/kaneliu120/pi-opendata-mcp) | pi package |

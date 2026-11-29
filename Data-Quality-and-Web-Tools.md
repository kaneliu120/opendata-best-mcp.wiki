# Data quality & web tools datasets

Utilities that validate contact data or extract content from public web pages.

3 sources in this category. These tools are not sold as spreadsheets; run them on [Apify Store](https://apify.com/lentic_clockss). Specification index: [https://kaneliu120.github.io/datasets/data-tools/](https://kaneliu120.github.io/datasets/data-tools/).

The **Channels** column links every place the source is published: OpenData Shop, Apify Store, RapidAPI, API.market, the MCP and x402 OpenAPI documents, the APIHub gateway OpenAPI document, the Actor wiki page and the specification page. MCP clients connect to `https://ai.opendata.best/mcp` or to the per-source endpoint `https://ai.opendata.best/s/<slug>/mcp` (slug shown in the Source column). See [API publishing channels](API-Publishing-Channels) for endpoint formats.

| Actor / Worker | Source | Free sample | Key fields | Channels |
|---|---|---|---|---|
| Email Risk Validator - Bulk Email Checker & MX Signals (Apify only) | web tool (`email-risk-validator`) | n/a | Bulk email verification for CRM and lead lists. Check syntax, MX, disposable/free/role domains, typo suggestions, and optional SMTP signals. Risk hygiene only — not ownership or inbox-delivery guarantee. | [Apify](https://apify.com/lentic_clockss/email-risk-validator) · [Actor wiki](https://kaneliu120.github.io/wiki/actors/email-risk-validator/) · [spec](https://kaneliu120.github.io/datasets/email-risk-validator/) |
| Phone Number Validator - Bulk Format & Carrier Lookup (Apify only) | web tool (`phone-number-intelligence`) | n/a | Bulk phone number validation API for CRM and lead lists. Normalize to E.164; return country, line type, carrier, location, and timezone. Format checks only — not live reachability, ownership, or OTP verification. | [Apify](https://apify.com/lentic_clockss/phone-number-intelligence) · [Actor wiki](https://kaneliu120.github.io/wiki/actors/phone-number-intelligence/) · [spec](https://kaneliu120.github.io/datasets/phone-number-intelligence/) |
| Stealth Web Scraper - HTML, Text & Contact Data (Apify only) | web tool (`stealth-web`) | n/a | Extract readable text, rendered HTML, CSS-selected fields, and public contact details (phones, emails, addresses, and social links) from public web URLs. Export structured JSON, CSV, or Excel for page monitoring, APIs, and AI agents via MCP. | [Apify](https://apify.com/lentic_clockss/stealth-web-scraper) · [Actor wiki](https://kaneliu120.github.io/wiki/actors/stealth-web/) · [spec](https://kaneliu120.github.io/datasets/stealth-web/) |

## How to get this data

1. **Apify and automation:** every source has an Apify Store Actor, which also runs in n8n, Make or Clay through the Apify integration with a spend cap.

The specification page of each source lists every input parameter, every output field, a sanitized sample preview, pricing, limits and FAQ; the Actor wiki page summarises all of its channels.

See also: [all categories](Home#dataset-categories) · [All Apify Actors and Workers](All-Apify-Actors-and-Workers) · [API publishing channels](API-Publishing-Channels) · [Spreadsheet shop vs MCP vs x402](Spreadsheet-Shop-vs-MCP-vs-x402)

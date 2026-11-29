# Data quality & web tools datasets

Utilities that validate contact data or extract content from public web pages.

3 sources in this category. These collectors are not sold as spreadsheets; run them through the MCP server, x402 or Apify. Specification index: [https://kaneliu120.github.io/datasets/data-tools/](https://kaneliu120.github.io/datasets/data-tools/).

| Dataset on OpenData Shop | Source | Specification | Free sample | Key fields | Other channels |
|---|---|---|---|---|---|
| Email Risk Validator - Bulk Email Checker & MX Signals (not sold as a spreadsheet) | web tool | [spec](https://kaneliu120.github.io/datasets/email-risk-validator/) | n/a | Bulk email verification for CRM and lead lists. Check syntax, MX, disposable/free/role domains, typo suggestions, and optional SMTP signals. Risk hygiene only — not ownership or inbox-delivery guarantee. | [Apify](https://apify.com/lentic_clockss/email-risk-validator) |
| Phone Number Validator - Bulk Format & Carrier Lookup (not sold as a spreadsheet) | web tool | [spec](https://kaneliu120.github.io/datasets/phone-number-intelligence/) | n/a | Bulk phone number validation API for CRM and lead lists. Normalize to E.164; return country, line type, carrier, location, and timezone. Format checks only — not live reachability, ownership, or OTP verification. | [Apify](https://apify.com/lentic_clockss/phone-number-intelligence) |
| Stealth Web Scraper - HTML, Text & Contact Data (not sold as a spreadsheet) | web tool | [spec](https://kaneliu120.github.io/datasets/stealth-web/) | n/a | Extract readable text, rendered HTML, CSS-selected fields, and public contact details (phones, emails, addresses, and social links) from public web URLs. Export structured JSON, CSV, or Excel for page monitoring, APIs, and AI agents via MCP. | [Apify](https://apify.com/lentic_clockss/stealth-web-scraper) |

## How to get this data

1. **Spreadsheet:** open the dataset on OpenData Shop, enter the place, search or URL, choose the number of rows and see the price before you pay (the first 1,000 rows cost $5.00 per 1,000 and additional rows $3.00 per 1,000, with a $1.00 minimum; the product page shows the exact price before you pay). Standard orders usually arrive within 24–48 hours.
2. **AI assistant:** connect the MCP server (see [Claude and Gemini MCP setup](Claude-and-Gemini-MCP-Setup)) and ask, for example, "Use opendata-best to get 10 rows from Email Risk Validator - Bulk Email Checker & MX Signals". Sources marked MCP are available there.
3. **Pay per call:** sources marked x402 can be called without an account at `https://x402.opendata.best/s/<site>/v1/<endpoint>`.
4. **Automation:** sources with an Apify link run in n8n, Make or Clay through the Apify integration with a spend cap.

The specification page of each source lists every input parameter, every output field, a sanitized sample preview, pricing, limits and FAQ.

See also: [all categories](Home#dataset-categories) · [Spreadsheet shop vs MCP vs x402](Spreadsheet-Shop-vs-MCP-vs-x402)

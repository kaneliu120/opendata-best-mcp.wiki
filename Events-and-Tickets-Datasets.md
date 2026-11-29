# Events & tickets datasets

Events, venues, performers and ticket listings with prices.

7 sources in this category. Order any of them as a CSV or Excel file on OpenData Shop: [https://shop.opendata.best/collections/events](https://shop.opendata.best/collections/events). Specification index: [https://kaneliu120.github.io/datasets/events/](https://kaneliu120.github.io/datasets/events/).

| Dataset on OpenData Shop | Source | Specification | Free sample | Key fields | Other channels |
|---|---|---|---|---|---|
| [AXS events \| venues, on-sale dates and ticket status](https://shop.opendata.best/products/axs-events) | axs.com | [spec](https://kaneliu120.github.io/datasets/axs-com/) | [CSV (3 rows)](https://shop.opendata.best/samples/axs-events.csv) | `source`, `eventId`, `title`, `name`, `url`, `market` | [Apify](https://apify.com/lentic_clockss/axs-scraper) · MCP · x402 · [RapidAPI](https://rapidapi.com/opendata-best-travel-and-events-data/api/axs-live-events-venues-and-tickets-data) |
| [Eventbrite Event Data \| Public Events, Organizers, Schedules & Ticket Tiers](https://shop.opendata.best/products/eventbrite-events) | eventbrite.com | [spec](https://kaneliu120.github.io/datasets/eventbrite-com/) | [CSV (3 rows)](https://shop.opendata.best/samples/eventbrite-events.csv) | `type`, `id`, `name`, `url`, `image`, `description` | [Apify](https://apify.com/lentic_clockss/eventbrite-scraper) · MCP · [RapidAPI](https://rapidapi.com/opendata-best-travel-and-events-data/api/eventbrite-events-organizers-and-tickets-data) |
| [Eventim Event & Ticket Data \| European Concerts, Venues & Ticket Prices](https://shop.opendata.best/products/eventim-events) | eventim.de | [spec](https://kaneliu120.github.io/datasets/eventim-com/) | [CSV (3 rows)](https://shop.opendata.best/samples/eventim-events.csv) | `type`, `host`, `id`, `productId`, `linkedEventId`, `sourceProductType` | [Apify](https://apify.com/lentic_clockss/eventim-scraper) · MCP · [RapidAPI](https://rapidapi.com/opendata-best-travel-and-events-data/api/eventim-europe-events-venues-and-tickets-data) |
| [Polymarket Prediction Odds & Volume Data \| Events, Probabilities & Market Status](https://shop.opendata.best/products/polymarket-odds) | polymarket.com | [spec](https://kaneliu120.github.io/datasets/polymarket-com/) | [CSV (3 rows)](https://shop.opendata.best/samples/polymarket-odds.csv) | `type`, `id`, `ticker`, `slug`, `title`, `description` | [Apify](https://apify.com/lentic_clockss/polymarket-scraper) · MCP · x402 |
| [SeatGeek Event & Listing Data \| Performers, Ticket Prices & Deal Scores](https://shop.opendata.best/products/seatgeek-events) | seatgeek.com | [spec](https://kaneliu120.github.io/datasets/seatgeek-com/) | [CSV (3 rows)](https://shop.opendata.best/samples/seatgeek-events.csv) | `id`, `eventId`, `title`, `shortTitle`, `type`, `status` | [Apify](https://apify.com/lentic_clockss/seatgeek-scraper) · MCP · x402 |
| [StubHub Ticket Resale Data \| Secondary Market Prices, Venues & Events](https://shop.opendata.best/products/stubhub-tickets) | stubhub.com | [spec](https://kaneliu120.github.io/datasets/stubhub-com/) | [CSV (2 rows)](https://shop.opendata.best/samples/stubhub-tickets.csv) | `title`, `eventId`, `url`, `lowestPrice`, `venueName`, `venueCity` | [Apify](https://apify.com/lentic_clockss/stubhub-scraper) · MCP · x402 · [RapidAPI](https://rapidapi.com/opendata-best-travel-and-events-data/api/stubhub-events-performers-and-tickets-data) |
| [Ticketmaster Event Data \| Concerts, Sports, Venues & Ticket Tiers](https://shop.opendata.best/products/ticketmaster-events) | ticketmaster.com | [spec](https://kaneliu120.github.io/datasets/ticketmaster-com/) | [CSV (2 rows)](https://shop.opendata.best/samples/ticketmaster-events.csv) | `title`, `eventId`, `url`, `venueName`, `venueCity`, `discoveryId` | [Apify](https://apify.com/lentic_clockss/ticketmaster-scraper) · MCP · x402 · [RapidAPI](https://rapidapi.com/opendata-best-travel-and-events-data/api/ticketmaster-events-venues-and-pricing-data) |

## How to get this data

1. **Spreadsheet:** open the dataset on OpenData Shop, enter the place, search or URL, choose the number of rows and see the price before you pay (the first 1,000 rows cost $5.00 per 1,000 and additional rows $3.00 per 1,000, with a $1.00 minimum; the product page shows the exact price before you pay). Standard orders usually arrive within 24–48 hours.
2. **AI assistant:** connect the MCP server (see [Claude and Gemini MCP setup](Claude-and-Gemini-MCP-Setup)) and ask, for example, "Use opendata-best to get 10 rows from axs.com". Sources marked MCP are available there.
3. **Pay per call:** sources marked x402 can be called without an account at `https://x402.opendata.best/s/<site>/v1/<endpoint>`.
4. **Automation:** sources with an Apify link run in n8n, Make or Clay through the Apify integration with a spend cap.

The specification page of each source lists every input parameter, every output field, a sanitized sample preview, pricing, limits and FAQ.

See also: [all categories](Home#dataset-categories) · [Spreadsheet shop vs MCP vs x402](Spreadsheet-Shop-vs-MCP-vs-x402)

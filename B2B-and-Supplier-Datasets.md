# B2B & suppliers datasets

Manufacturers, suppliers, wholesale offers and industrial company directories.

9 sources in this category. Order any of them as a CSV or Excel file on OpenData Shop: [https://shop.opendata.best/collections/b2b](https://shop.opendata.best/collections/b2b). Specification index: [https://kaneliu120.github.io/datasets/b2b/](https://kaneliu120.github.io/datasets/b2b/).

| Dataset on OpenData Shop | Source | Specification | Free sample | Key fields | Other channels |
|---|---|---|---|---|---|
| [Europages European B2B Directory Data \| Manufacturers, Suppliers & Categories](https://shop.opendata.best/products/europages-companies) | europages.co.uk | [spec](https://kaneliu120.github.io/datasets/europages-com/) | [CSV (3 rows)](https://shop.opendata.best/samples/europages-companies.csv) | `type`, `market`, `name`, `title`, `url`, `companyId` | [Apify](https://apify.com/lentic_clockss/europages-scraper) · MCP · x402 |
| [Faire Wholesale Brand & Product Data \| Boutique Brands, Prices & MOQs](https://shop.opendata.best/products/faire-wholesale) | faire.com | [spec](https://kaneliu120.github.io/datasets/faire-com/) | [CSV (3 rows)](https://shop.opendata.best/samples/faire-wholesale.csv) | `productToken`, `brandToken`, `name`, `title`, `state`, `isNew` | [Apify](https://apify.com/lentic_clockss/faire-scraper) · MCP · x402 |
| [Global Sources Verified Supplier Data \| OEM/ODM Manufacturers & Trade Shows](https://shop.opendata.best/products/globalsources-suppliers) | globalsources.com | [spec](https://kaneliu120.github.io/datasets/globalsources-com/) | [CSV (3 rows)](https://shop.opendata.best/samples/globalsources-suppliers.csv) | `orgId`, `leadTime`, `categoryId`, `tradeShow`, `firstOnlineDate`, `maxContractLevel` | [Apify](https://apify.com/lentic_clockss/globalsources-scraper) · MCP · x402 |
| [IndiaMART B2B Supplier Data \| Wholesale Products, Prices, Cities & Manufacturers](https://shop.opendata.best/products/indiamart-suppliers) | indiamart.com | [spec](https://kaneliu120.github.io/datasets/indiamart-com/) | [CSV (3 rows)](https://shop.opendata.best/samples/indiamart-suppliers.csv) | `dispId`, `title`, `originalTitle`, `productUrl`, `url`, `mobileProductUrl` | [Apify](https://apify.com/lentic_clockss/indiamart-scraper) · MCP |
| [iPROS \| Japan B2B products and companies](https://shop.opendata.best/products/ipros-b2b) | ipros.com | [spec](https://kaneliu120.github.io/datasets/ipros-com/) | [CSV (3 rows)](https://shop.opendata.best/samples/ipros-b2b.csv) | `type`, `productId`, `name`, `title`, `url`, `description` | [Apify](https://apify.com/lentic_clockss/ipros-scraper) · MCP |
| [Kompass Global B2B Directory Data \| Companies, Products & Industry Classifications](https://shop.opendata.best/products/kompass-companies) | kompass.com | [spec](https://kaneliu120.github.io/datasets/kompass-com/) | [CSV (2 rows)](https://shop.opendata.best/samples/kompass-companies.csv) | `title`, `name`, `productId`, `url`, `country`, `companyName` | [Apify](https://apify.com/lentic_clockss/kompass-scraper) · MCP |
| [MonotaRO Japan MRO Catalog Data \| Industrial Tools, Hardware, SKUs & JPY Prices](https://shop.opendata.best/products/monotaro-mro) | monotaro.com | [spec](https://kaneliu120.github.io/datasets/monotaro-com/) | [CSV (2 rows)](https://shop.opendata.best/samples/monotaro-mro.csv) | `name`, `url`, `reviewCount`, `salesPrice`, `taxPrice`, `avgReviewRank` | [Apify](https://apify.com/lentic_clockss/monotaro-scraper) · MCP · x402 |
| [Thomasnet US Industrial Supplier Data \| Manufacturers, Capabilities & Profiles](https://shop.opendata.best/products/thomasnet-suppliers) | thomasnet.com | [spec](https://kaneliu120.github.io/datasets/thomasnet-com/) | [CSV (2 rows)](https://shop.opendata.best/samples/thomasnet-suppliers.csv) | `title`, `name`, `url`, `address`, `tgramsId`, `profileUrl` | [Apify](https://apify.com/lentic_clockss/thomasnet-scraper) · MCP · x402 |
| [Xometry Manufacturing Capabilities Data \| Processes, Materials & Case Studies](https://shop.opendata.best/products/xometry-capabilities) | xometry.com | [spec](https://kaneliu120.github.io/datasets/xometry-com/) | [CSV (3 rows)](https://shop.opendata.best/samples/xometry-capabilities.csv) | `uid`, `title`, `url`, `domain`, `country`, `children` | [Apify](https://apify.com/lentic_clockss/xometry-scraper) · MCP · x402 |

## How to get this data

1. **Spreadsheet:** open the dataset on OpenData Shop, enter the place, search or URL, choose the number of rows and see the price before you pay (the first 1,000 rows cost $5.00 per 1,000 and additional rows $3.00 per 1,000, with a $1.00 minimum; the product page shows the exact price before you pay). Standard orders usually arrive within 24–48 hours.
2. **AI assistant:** connect the MCP server (see [Claude and Gemini MCP setup](Claude-and-Gemini-MCP-Setup)) and ask, for example, "Use opendata-best to get 10 rows from europages.co.uk". Sources marked MCP are available there.
3. **Pay per call:** sources marked x402 can be called without an account at `https://x402.opendata.best/s/<site>/v1/<endpoint>`.
4. **Automation:** sources with an Apify link run in n8n, Make or Clay through the Apify integration with a spend cap.

The specification page of each source lists every input parameter, every output field, a sanitized sample preview, pricing, limits and FAQ.

See also: [all categories](Home#dataset-categories) · [Spreadsheet shop vs MCP vs x402](Spreadsheet-Shop-vs-MCP-vs-x402)

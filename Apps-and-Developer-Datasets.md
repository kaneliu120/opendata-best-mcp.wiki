# Apps & developers datasets

App store listings, developer repositories and AI model hubs.

4 sources in this category. Order any of them as a CSV or Excel file on OpenData Shop: [https://shop.opendata.best/collections/apps-developers](https://shop.opendata.best/collections/apps-developers). Specification index: [https://kaneliu120.github.io/datasets/apps-developers/](https://kaneliu120.github.io/datasets/apps-developers/).

| Dataset on OpenData Shop | Source | Specification | Free sample | Key fields | Other channels |
|---|---|---|---|---|---|
| [App Store apps \| ratings, chart ranks, developers](https://shop.opendata.best/products/app-store-apps) | apps.apple.com | [spec](https://kaneliu120.github.io/datasets/apps-apple-com/) | [CSV (3 rows)](https://shop.opendata.best/samples/app-store-apps.csv) | `adamId`, `bundleId`, `title`, `name`, `subtitle`, `rating` | [Apify](https://apify.com/lentic_clockss/apple-app-store-scraper) · MCP · x402 |
| [GitHub repositories \| stars, forks, language, topics](https://shop.opendata.best/products/github-repositories) | github.com | [spec](https://kaneliu120.github.io/datasets/github-com/) | [CSV (3 rows)](https://shop.opendata.best/samples/github-repositories.csv) | `kind`, `id`, `hlName`, `language`, `topics`, `repoId` | [Apify](https://apify.com/lentic_clockss/github-scraper) · MCP · x402 · [RapidAPI](https://rapidapi.com/opendata-best-developer-ai-and-web-data/api/github-repositories-issues-and-profiles-data) |
| [Google Play apps \| installs, ratings, developer contacts](https://shop.opendata.best/products/google-play-apps) | play.google.com | [spec](https://kaneliu120.github.io/datasets/play-google-com/) | [CSV (2 rows)](https://shop.opendata.best/samples/google-play-apps.csv) | `packageId`, `name`, `developer`, `developerId`, `applicationCategory`, `ratingValue` | [Apify](https://apify.com/lentic_clockss/google-play-scraper) · MCP · x402 |
| [Hugging Face models & datasets \| downloads, likes, tasks](https://shop.opendata.best/products/huggingface-models) | huggingface.co | [spec](https://kaneliu120.github.io/datasets/huggingface-co/) | [CSV (3 rows)](https://shop.opendata.best/samples/huggingface-models.csv) | `id`, `modelId`, `owner`, `name`, `kind`, `url` | [Apify](https://apify.com/lentic_clockss/huggingface-scraper) · MCP · x402 · [RapidAPI](https://rapidapi.com/opendata-best-developer-ai-and-web-data/api/hugging-face-models-datasets-and-spaces-data) |

## How to get this data

1. **Spreadsheet:** open the dataset on OpenData Shop, enter the place, search or URL, choose the number of rows and see the price before you pay (the first 1,000 rows cost $5.00 per 1,000 and additional rows $3.00 per 1,000, with a $1.00 minimum; the product page shows the exact price before you pay). Standard orders usually arrive within 24–48 hours.
2. **AI assistant:** connect the MCP server (see [Claude and Gemini MCP setup](Claude-and-Gemini-MCP-Setup)) and ask, for example, "Use opendata-best to get 10 rows from apps.apple.com". Sources marked MCP are available there.
3. **Pay per call:** sources marked x402 can be called without an account at `https://x402.opendata.best/s/<site>/v1/<endpoint>`.
4. **Automation:** sources with an Apify link run in n8n, Make or Clay through the Apify integration with a spend cap.

The specification page of each source lists every input parameter, every output field, a sanitized sample preview, pricing, limits and FAQ.

See also: [all categories](Home#dataset-categories) · [Spreadsheet shop vs MCP vs x402](Spreadsheet-Shop-vs-MCP-vs-x402)

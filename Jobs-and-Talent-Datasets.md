# Jobs & talent datasets

Job postings, freelance gigs and company hiring data.

8 sources in this category. Order any of them as a CSV or Excel file on OpenData Shop: [https://shop.opendata.best/collections/jobs](https://shop.opendata.best/collections/jobs). Specification index: [https://kaneliu120.github.io/datasets/jobs/](https://kaneliu120.github.io/datasets/jobs/).

| Dataset on OpenData Shop | Source | Specification | Free sample | Key fields | Other channels |
|---|---|---|---|---|---|
| [Bayt Middle East Jobs & Hiring Directory](https://shop.opendata.best/products/bayt-jobs-list) | bayt.com | [spec](https://kaneliu120.github.io/datasets/bayt-com/) | [CSV (3 rows)](https://shop.opendata.best/samples/bayt-jobs-list.csv) | `jobId`, `listingId`, `dataType`, `type`, `channel`, `title` | [Apify](https://apify.com/lentic_clockss/bayt-scraper) · MCP · x402 · [RapidAPI](https://rapidapi.com/opendata-best-jobs-and-talent-data/api/bayt-middle-east-jobs-and-companies) |
| [Fiverr Gigs & Service Pricing](https://shop.opendata.best/products/fiverr-gigs) | fiverr.com | [spec](https://kaneliu120.github.io/datasets/fiverr-com/) | [CSV (2 rows)](https://shop.opendata.best/samples/fiverr-gigs.csv) | `gig_id`, `title`, `seller_username`, `seller_level`, `price`, `currency` | [Apify](https://apify.com/lentic_clockss/fiverr-programming-tech-gigs-scraper) · MCP · x402 · [RapidAPI](https://rapidapi.com/opendata-best-jobs-and-talent-data/api/fiverr-gigs-reviews-and-sellers) |
| [Freelancer.com Projects & Bid Activity](https://shop.opendata.best/products/freelancer-jobs-list) | freelancer.com | [spec](https://kaneliu120.github.io/datasets/freelancer-com/) | [CSV (3 rows)](https://shop.opendata.best/samples/freelancer-jobs-list.csv) | `id`, `projectUrl`, `projectId`, `seoUrl`, `title`, `status` | [Apify](https://apify.com/lentic_clockss/freelancer-scraper) · MCP · x402 · [RapidAPI](https://rapidapi.com/opendata-best-jobs-and-talent-data/api/freelancer-jobs-profiles-and-contests) |
| [Glassdoor jobs \| US UK DE IN](https://shop.opendata.best/products/glassdoor-jobs) | glassdoor.com | [spec](https://kaneliu120.github.io/datasets/glassdoor-com/) | [CSV (3 rows)](https://shop.opendata.best/samples/glassdoor-jobs.csv) | `dataType`, `jobListingId`, `listingId`, `title`, `name`, `type` | [Apify](https://apify.com/lentic_clockss/glassdoor-scraper) · MCP · x402 · [RapidAPI](https://rapidapi.com/opendata-best-jobs-and-talent-data/api/glassdoor-jobs-reviews-and-salaries) |
| [Indeed jobs](https://shop.opendata.best/products/indeed-jobs-list) | indeed.com | [spec](https://kaneliu120.github.io/datasets/indeed-com/) | [CSV (3 rows)](https://shop.opendata.best/samples/indeed-jobs-list.csv) | `source`, `job_id`, `job_id_hash`, `jobKey`, `title`, `company` | [Apify](https://apify.com/lentic_clockss/indeed-jobs-scraper) · MCP · x402 · [RapidAPI](https://rapidapi.com/opendata-best-jobs-and-talent-data/api/indeed-global-job-search) |
| [LinkedIn jobs](https://shop.opendata.best/products/linkedin-jobs-list) |  | [spec](https://kaneliu120.github.io/datasets/linkedin-com/) | [CSV (2 rows)](https://shop.opendata.best/samples/linkedin-jobs-list.csv) | `jobId`, `jobTitle`, `companyName`, `companyUrl`, `location`, `postedAt` | [Apify](https://apify.com/lentic_clockss/linkedin-jobs-scraper) |
| [SEEK Jobs & Salary Research \| AU NZ HK SG](https://shop.opendata.best/products/seek-jobs-list) | seek.com.au | [spec](https://kaneliu120.github.io/datasets/seek-com/) | [CSV (3 rows)](https://shop.opendata.best/samples/seek-jobs-list.csv) | `name`, `type`, `status`, `country`, `authority`, `source` | [Apify](https://apify.com/lentic_clockss/seek-scraper) · MCP · x402 · [RapidAPI](https://rapidapi.com/opendata-best-jobs-and-talent-data/api/seek-jobs-reviews-and-salaries) |
| [Upwork Jobs & Freelance Demand](https://shop.opendata.best/products/upwork-jobs-list) | upwork.com | [spec](https://kaneliu120.github.io/datasets/upwork-com/) | [CSV (3 rows)](https://shop.opendata.best/samples/upwork-jobs-list.csv) | `id`, `jobId`, `title`, `description`, `jobUrl`, `searchKeyword` | [Apify](https://apify.com/lentic_clockss/upwork-jobs-scraper) · MCP · x402 · [RapidAPI](https://rapidapi.com/opendata-best-jobs-and-talent-data/api/upwork-jobs-freelancers-and-services) |

## How to get this data

1. **Spreadsheet:** open the dataset on OpenData Shop, enter the place, search or URL, choose the number of rows and see the price before you pay (the first 1,000 rows cost $5.00 per 1,000 and additional rows $3.00 per 1,000, with a $1.00 minimum; the product page shows the exact price before you pay). Standard orders usually arrive within 24–48 hours.
2. **AI assistant:** connect the MCP server (see [Claude and Gemini MCP setup](Claude-and-Gemini-MCP-Setup)) and ask, for example, "Use opendata-best to get 10 rows from bayt.com". Sources marked MCP are available there.
3. **Pay per call:** sources marked x402 can be called without an account at `https://x402.opendata.best/s/<site>/v1/<endpoint>`.
4. **Automation:** sources with an Apify link run in n8n, Make or Clay through the Apify integration with a spend cap.

The specification page of each source lists every input parameter, every output field, a sanitized sample preview, pricing, limits and FAQ.

See also: [all categories](Home#dataset-categories) · [Spreadsheet shop vs MCP vs x402](Spreadsheet-Shop-vs-MCP-vs-x402)

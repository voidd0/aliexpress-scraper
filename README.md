# AliExpress Scraper: export to CSV or JSON with Python, Node.js or curl

Scrape AliExpress search results into product rows: product ID, title, sale price, original price, discount, star rating, units sold, Choice and shipping flags, delivery estimate, image and link.

This repository has ready scripts for the [AliExpress Scraper: Prices, Sold Counts | $1.50 per 1,000](https://apify.com/v0iddo/aliexpress-scraper) Actor on Apify. The Actor does the
fetching, paging and cleaning; the scripts here run it with your input and save the results as a CSV or JSON file.

## Quick start

1. Create an Apify account and copy your API token from
   [Console > Settings > Integrations](https://console.apify.com/settings/integrations).
2. Install the client and run the script with the example input:

```bash
pip install "apify-client>=2"
export APIFY_TOKEN=your_token
python run.py input.json -o results.csv --max-items 50
```

Edit `input.json` for your own run. You can also run the Actor in the browser on its
[Apify page](https://apify.com/v0iddo/aliexpress-scraper), schedule it there, and connect its output to Google Sheets, Slack, Zapier or Make.

## Input

The example input (`input.json`):

```json
{
  "searchTerms": [
    "wireless earbuds"
  ],
  "maxPages": 1,
  "maxItems": 20
}
```

| Field | Type | What it does |
| --- | --- | --- |
| `searchTerms` | array | What you would type into the AliExpress search box, one per line. |
| `searchUrls` | array | Optional aliexpress.com search URLs (https://www.aliexpress.com/w/wholesale-....html). |
| `sort` | string | Sort order for search terms (URLs keep their own). |
| `maxPages` | integer | How many result pages (60 products each) to read per search. |
| `includeAds` | boolean | Keep promoted products (they are marked with ad = true). |
| `maxItems` | integer | The run stops after this many result rows. |

## Output

One row per result. A real row from a run of the example input (more in
[`examples/sample-output.json`](examples/sample-output.json)):

```json
{
  "searchTerm": "wireless earbuds",
  "page": 1,
  "position": 1,
  "productId": "3256811621288203",
  "title": "2026 New Air 3【 Pro3 】 Bluetooth Wireless Earbuds With Heart Rate Monitoring, Active Noise Cancellation Headphones, Waterproof for Daily Use, For IPhone IOS Smartphone, Gaming /Sports /Fitness Earphones.",
  "price": 13.52,
  "originalPrice": null,
  "discountPercent": 76,
  "currency": "USD",
  "rating": 4.9,
  "sold": 4000,
  "soldText": "4K+ sold",
  "choice": false,
  "freeShipping": true,
  "delivery": "Fastest delivery in 4 days",
  "ad": false,
  "image": "https://ae-pic-a1.aliexpress-media.com/kf/Sa57a4580c1274b01988d5df3fa8e76cbx.jpg",
  "url": "https://www.aliexpress.com/item/3256811621288203.html"
}
```

Fields: `searchTerm`, `page`, `position`, `productId`, `title`, `price`, `originalPrice`, `discountPercent`, `currency`, `rating`, `sold`, `soldText`, `choice`, `freeShipping`, `delivery`, `ad`, `image`, `url`.

## Node.js

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('v0iddo/aliexpress-scraper').call({"searchTerms": ["wireless earbuds"], "maxPages": 1, "maxItems": 20});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
```

Full example: [`examples/node/run.mjs`](examples/node/run.mjs).

## Any language: one HTTP request

```bash
curl -X POST "https://api.apify.com/v2/acts/v0iddo~aliexpress-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"searchTerms": ["wireless earbuds"], "maxPages": 1, "maxItems": 20}'
```

The response is the JSON array of results.

## Cost

The Actor is paid per result: **$1.50 per 1,000 results**, nothing per run. `maxItems` caps the rows, and so the cost, of one run. A new Apify account gets $5 of platform credit every month.

## License

MIT for the code in this repository. Made by [vøiddo](https://voiddo.com/?src=gh).

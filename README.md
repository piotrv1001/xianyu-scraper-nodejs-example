# How to Scrape Xianyu (Goofish) Listings in Node.js

This example shows how to scrape product listings from [Xianyu](https://www.goofish.com/) (also known as Goofish) — China's largest second-hand marketplace — using the [Xianyu / Goofish Listings Scraper](https://apify.com/piotrv1001/xianyu-goofish-listings-scraper) actor on Apify. No browser automation or reverse engineering required: just call the actor via the Apify API client and get structured data back.

![Xianyu scraper results showing listings with prices, images, and seller details](./xianyu_results.png)

## What this example does

- Calls the Xianyu / Goofish Listings Scraper actor with a list of search keywords
- Passes an input object specifying which products to search for
- Waits for the actor run to complete
- Fetches results from the Apify dataset
- Prints each listing to the console

## Prerequisites

- [Node.js](https://nodejs.org/) v18 or higher
- An [Apify account](https://console.apify.com/) (free tier works)
- Your [Apify API token](https://console.apify.com/settings/integrations)

## Installation

```bash
npm install
```

## Environment setup

Copy `.env.example` to `.env` and add your Apify API token:

```bash
cp .env.example .env
```

Then edit `.env`:

```env
APIFY_TOKEN=your_apify_token_here
```

## Usage

```bash
npm start
```

## Code example

```js
import { ApifyClient } from 'apify-client';
import 'dotenv/config';

// Initialize the ApifyClient with your Apify API token
// Set APIFY_TOKEN in your .env file (copy .env.example to get started)
const client = new ApifyClient({
    token: process.env.APIFY_TOKEN,
});

// Prepare Actor input
const input = {
    "keywords": [
        "iphone",
        "macbook"
    ]
};

// Run the Actor and wait for it to finish
const run = await client.actor("piotrv1001/xianyu-goofish-listings-scraper").call(input);

// Fetch and print Actor results from the run's dataset (if any)
console.log('Results from dataset');
console.log(`💾 Check your data here: https://console.apify.com/storage/datasets/${run.defaultDatasetId}`);
const { items } = await client.dataset(run.defaultDatasetId).listItems();
items.forEach((item) => {
    console.dir(item);
});

// 📚 Want to learn more 📖? Go to → https://docs.apify.com/api/client/js/docs
```

## Example output

See [`sample-output.json`](./sample-output.json) for a complete example. Each listing includes:

| Field | Description |
|---|---|
| `itemId` | Unique listing ID |
| `url` | Direct link to the listing on Goofish |
| `title` | Listing title (in Chinese) |
| `price` | Listed price |
| `currency` | Always `CNY` |
| `city` | Seller's city |
| `condition` | Item condition (e.g. 全新 = brand new, 9成新 = 90% new) |
| `seller` | Seller username |
| `mainImage` | Primary listing image URL |
| `images` | All listing image URLs |
| `wantCount` | Number of users who "want" this item |
| `freeShipping` | Whether free shipping is offered |
| `acceptsBargain` | Whether the seller accepts offers |
| `listedAt` | When the item was listed |
| `scrapedAt` | When the data was scraped |
| `description` | Full listing description *(detail mode)* |
| `views` | View count *(detail mode)* |
| `sellerRating` | Seller rating percentage *(detail mode)* |
| `sellerSoldCount` | Number of items sold by the seller *(detail mode)* |
| `sellerSince` | How long the seller has been on Xianyu *(detail mode)* |
| `escrowTransaction` | Whether escrow payment is supported *(detail mode)* |

## Use cases

- **Price research** — monitor second-hand prices for electronics, collectibles, or luxury goods on the Chinese resale market
- **Competitive intelligence** — track supply and pricing trends for specific product categories
- **Market entry analysis** — understand demand signals (want counts, views) before entering a niche
- **Cross-border arbitrage** — identify underpriced items for resale in other markets
- **Academic research** — study consumer behavior and pricing dynamics on China's largest C2C platform

## Try the actor on Apify

**[Open the Xianyu / Goofish Listings Scraper on Apify](https://apify.com/piotrv1001/xianyu-goofish-listings-scraper)**

## Related resources

- [Full guide: How to Scrape Xianyu Listings](https://www.falconscrape.com/blog/how-to-scrape-xianyu-listings)
- [Apify JavaScript client docs](https://docs.apify.com/api/client/js/docs)

## License

MIT

[Hobbycraft Scraper](https://apify.com/studio-amba/hobbycraft-scraper?fpr=data)

# Hobbycraft Scraper

Scrapes arts, crafts, and hobby supplies from hobbycraft.co.uk -- the UK's largest craft retailer.

## Input

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `startUrls` | Array | No | Hobbycraft category or product URLs |
| `searchQuery` | String | No | Search term (e.g., "yarn", "acrylic paint") |
| `maxResults` | Integer | No | Max products (default: 100) |
| `proxyConfiguration` | Object | No | Proxy settings |

Defaults to searching "yarn" if no input given.

## Output

| Field | Type | Example |
| --- | --- | --- |
| `name` | String | `"Stylecraft Special DK Yarn 100g"` |
| `brand` | String | `"Stylecraft"` |
| `price` | Number | `2.50` |
| `originalPrice` | Number | `3.00` |
| `currency` | String | `"GBP"` |
| `sku` | String | `"HC123456"` |
| `inStock` | Boolean | `true` |
| `rating` | Number | `4.8` |
| `reviewCount` | Number | `156` |
| `imageUrl` | String | Product photo |
| `imageUrls` | Array | Gallery images |
| `category` | String | `"Knitting & Crochet > Yarn"` |
| `description` | String | Product description |

## How it works

Product links are found on listing pages via `/product/` URL patterns and JSON-LD ItemList data. Each product page is then scraped using JSON-LD Product data as the primary source, with HTML selectors as fallback.

## Cost

About **$0.30 per 1,000 products**. Prices in GBP.
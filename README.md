<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=swappie-scraper"><img src="images/banner.png" alt="Swappie Scraper API by Piloterr – scrape Swappie data as JSON" width="100%"></a>
</p>

# Swappie Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=swappie-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Swappie Scraper API** lets you extract public data from Swappie as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Swappie Product API** — Read a Swappie refurbished model page: price, colour, storage, grade and availability of the variant it shows.
- **Swappie Search API** — Search refurbished iPhone, iPad, MacBook and AirPods on Swappie and get models, prices in euros, storage, colours and URLs.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Swappie Product API](#swappie-product-api) | `/v2/swappie/product` | 100 | Read a Swappie refurbished model page |
| [Swappie Search API](#swappie-search-api) | `/v2/swappie/search` | 100 | Search refurbished iPhone, iPad, MacBook and AirPods on Swappie and get models, prices in euros, storage, colours and URLs. |

## Table of contents

- [How it works](#how-it-works)
- [Swappie Product API](#swappie-product-api)
- [Swappie Search API](#swappie-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=swappie-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Swappie Product API

Read a Swappie refurbished model page: price, colour, storage, grade and availability of the variant it shows.

`GET | POST https://api.piloterr.com/v2/swappie/product` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A Swappie model link on swappie.com, or its slug. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/swappie/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://swappie.com/en/model/iphone-13/",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type SwappieProduct = {
  id?: string;
  url?: string;
  brand?: string;
  color?: string;
  grade?: string;
  image?: string;
  price?: number;
  title?: string;
  storage?: string;
  currency?: string;
  availability?: string;
  price_display?: string;
};

const params = new URLSearchParams({
  "query": "https://swappie.com/en/model/iphone-13/",
});

const response = await fetch(`https://api.piloterr.com/v2/swappie/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as SwappieProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/swappie/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://swappie.com/en/model/iphone-13/"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "SMAP335MD-PB",
  "url": "https://swappie.com/en/model/iphone-13/",
  "brand": "Apple",
  "color": "Midnight",
  "grade": "D",
  "image": "https://assets.swappie.com/cdn-cgi/image/width=640,height=640,fit=contain,format=auto/swappie-iphone-13-midnight.png",
  "price": 259,
  "title": "iPhone 13",
  "storage": "128 GB",
  "currency": "EUR",
  "availability": "in_stock",
  "price_display": "€259"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string | Swappie SKU of the variant shown. |
| `url` | string | Model page. |
| `brand` | string | Maker. |
| `color` | string | Colour of the variant. |
| `grade` | string | Condition grade code of the variant. |
| `image` | string | First image of the variant, or null. |
| `price` | integer | Price of the variant. |
| `title` | string | Model name. |
| `storage` | string | Storage of the variant. |
| `currency` | string | Currency code. |
| `availability` | string | in_stock, out_of_stock or null. |
| `price_display` | string | Price as text. |

## Swappie Search API

Search refurbished iPhone, iPad, MacBook and AirPods on Swappie and get models, prices in euros, storage, colours and URLs.

`GET | POST https://api.piloterr.com/v2/swappie/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A keyword naming a model, or a swappie.com catalogue URL. |
| `page` | number | — | Page number, from 1, with up to 10 models per page. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/swappie/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "iphone pro",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type SwappieSearch = {
  results?: {
    id?: string;
    url?: string;
    image?: string;
    price?: number;
    title?: string;
    colors?: string;
    storage?: string;
    currency?: string;
    price_display?: string;
  }[];
  pagination?: {
    next?: unknown;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "iphone pro",
});

const response = await fetch(`https://api.piloterr.com/v2/swappie/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as SwappieSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/swappie/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "iphone pro"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "SMAP775MB",
      "url": "https://swappie.com/en/model/iphone-16-pro-max/",
      "image": "https://assets.swappie.com/cdn-cgi/image/width=640,height=640,fit=contain,format=auto/swappie-iphone-16-pro-max-desert-titanium.png",
      "price": 769,
      "title": "iPhone 16 Pro Max",
      "colors": "Black Titanium, Desert Titanium, Natural Titanium, White Titanium",
      "storage": "256 GB",
      "currency": "EUR",
      "price_display": "€769"
    },
    {
      "id": "SMAP832MD",
      "url": "https://swappie.com/en/model/iphone-17-pro/",
      "image": "https://assets.swappie.com/cdn-cgi/image/width=640,height=640,fit=contain,format=auto/swappie-iphone-17-pro-cosmic-orange.png",
      "price": 999,
      "title": "iPhone 17 Pro",
      "colors": "Cosmic Orange, Deep Blue, Silver",
      "storage": "256 GB",
      "currency": "EUR",
      "price_display": "€999"
    }
  ],
  "pagination": {
    "next": null,
    "page": 2,
    "per_page": 4,
    "total_pages": 2,
    "total_results": 14
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Models: id, title, url, image, price, price_display, storage, colors and currency. |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].image` | string |  |
| `results[].price` | integer |  |
| `results[].title` | string |  |
| `results[].colors` | string |  |
| `results[].storage` | string |  |
| `results[].currency` | string |  |
| `results[].price_display` | string |  |
| `pagination` | object | page, per_page, total_results, total_pages and next. |
| `pagination.next` | null |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Search |
|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`product`](examples/php/product.php) | [`search`](examples/php/search.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`product`](examples/go/product.go) | [`search`](examples/go/search.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Swappie plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=swappie-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Swappie?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/swappie/product` **100**, `/v2/swappie/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=swappie-scraper) for plans.

### What data does the Swappie API return?

Each endpoint returns structured JSON: **Swappie Product** — `id`, `url`, `brand`, `color`, `grade`, `image`; **Swappie Search** — `results[]`, `results[].id`, `results[].url`, `results[].image`, `results[].price`, `results[].title`.

### How do I paginate Swappie results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [Agriaffaires Scraper API](https://github.com/piloterr/agriaffaires-scraper)
- [AllKeyShop Scraper API](https://github.com/piloterr/allkeyshop-scraper)
- [Amber Scraper API](https://github.com/piloterr/amberstudent-scraper)
- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Arabam Scraper API](https://github.com/piloterr/arabam-scraper)
- [Artnet Scraper API](https://github.com/piloterr/artnet-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=swappie-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=swappie-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=swappie-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=swappie-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Swappie is a trademark of its respective owner. This repository is not affiliated with or endorsed by Swappie. Examples are released under the MIT license.</sub>

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=bing-scraper"><img src="images/banner.png" alt="Bing Scraper API by Piloterr – scrape Bing data as JSON" width="100%"></a>
</p>

# Bing Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=bing-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Bing Scraper API** lets you extract public data from Bing as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Bing Search API** — Returns Bing web results for a search query: title, link, snippet and paging, for SEO tracking and research by country or market.

Use it for SEO rank tracking, SERP monitoring, ad intelligence, market research or grounding LLM answers with fresh search results.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Bing Search API](#bing-search-api) | `/v2/bing/search` | 100 | Returns Bing web results for a search query |

## Table of contents

- [How it works](#how-it-works)
- [Bing Search API](#bing-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=bing-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Bing Search API

Returns Bing web results for a search query: title, link, snippet and paging, for SEO tracking and research by country or market.

`GET | POST https://api.piloterr.com/v2/bing/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | The search text sent to Bing. Operators such as site: and intitle: can be used inside it. |
| `page` | number | — | Result page, starting at 1. Country and market targeting apply to the first page. |
| `num` | number | — | Requested number of results per page, from 10 to 50. Bing treats it as a suggestion, so the count returned can differ. |
| `location` | string | — | City or region the search starts from. Without lat and lon, its coordinates are looked up from the name. |
| `lat` | number | — | Latitude of the search origin, sent together with lon. |
| `lon` | number | — | Longitude of the search origin, sent together with lat. |
| `mkt` | string | — | Market as language and country. When neither mkt nor cc is sent, en-US is used. Cannot be used together with cc. |
| `cc` | string | — | Two-letter country code to search from. When neither cc nor mkt is sent, us is used. Cannot be used together with mkt. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/bing/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "meilleur aspirateur sans fil",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type BingSearch = {
  pagination?: {
    next?: number;
    current?: number;
    other_pages?: number[];
    has_next_page?: boolean;
  };
  organic_results?: {
    date?: string;
    link?: string;
    title?: string;
    domain?: string;
    snippet?: string;
    position?: number;
    displayed_link?: string;
    snippet_matched?: string[];
  }[];
  search_parameters?: {
    q?: string;
    cc?: string;
    lat?: unknown;
    lon?: unknown;
    mkt?: unknown;
    num?: unknown;
    page?: number;
    engine?: string;
    location?: unknown;
    bing_domain?: string;
  };
  search_information?: {
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "meilleur aspirateur sans fil",
});

const response = await fetch(`https://api.piloterr.com/v2/bing/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as BingSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/bing/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "meilleur aspirateur sans fil"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "pagination": {
    "next": 2,
    "current": 1,
    "other_pages": [
      2,
      3
    ],
    "has_next_page": true
  },
  "organic_results": [
    {
      "date": "Oct 11, 2026",
      "link": "https://maniaques.fr/meilleur-aspirateur-sans-fil-comparatif/",
      "title": "Comparatif des 5 meilleurs aspirateurs sans fil testés en 2026",
      "domain": "maniaques.fr",
      "snippet": "Oct 11, 2026 · En conclusion, quel est le meilleur aspirateur sans fil à choisir ? Pour conclure, voici un résumé rapide de notre guide …",
      "position": 1,
      "displayed_link": "https://maniaques.fr › meilleur-aspirateur-sans-fil-comparatif",
      "snippet_matched": [
        "meilleur",
        "aspirateur"
      ]
    },
    {
      "date": "Sep 29, 2026",
      "link": "https://meilleurtest.fr/comparatif-aspirateur-sans-fil/",
      "title": "Meilleur aspirateur sans fil 2026 : 39 analysés, 5 retenus",
      "domain": "meilleurtest.fr",
      "snippet": "Sep 29, 2026 · De nombreux modèles inondent le marché, mais les caractéristiques comme la puissance, accessoires, autonomie, …",
      "position": 2,
      "displayed_link": "https://meilleurtest.fr › comparatif-aspirateur-sans-fil",
      "snippet_matched": []
    }
  ],
  "search_parameters": {
    "q": "meilleur aspirateur sans fil",
    "cc": "fr",
    "lat": null,
    "lon": null,
    "mkt": null,
    "num": null,
    "page": 1,
    "engine": "bing",
    "location": null,
    "bing_domain": "bing.com"
  },
  "search_information": {
    "total_results": 43100
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `pagination` | object | Current page, other page numbers shown by Bing, whether a next page exists and its number. |
| `pagination.next` | integer |  |
| `pagination.current` | integer |  |
| `pagination.other_pages` | integer[] |  |
| `pagination.has_next_page` | boolean |  |
| `organic_results[]` | object[] | Organic results in page order: position, title, link, domain, displayed link, matched query words, snippet and, when shown, date. |
| `organic_results[].date` | string |  |
| `organic_results[].link` | string |  |
| `organic_results[].title` | string |  |
| `organic_results[].domain` | string |  |
| `organic_results[].snippet` | string |  |
| `organic_results[].position` | integer |  |
| `organic_results[].displayed_link` | string |  |
| `organic_results[].snippet_matched` | string[] |  |
| `search_parameters` | object | The query, engine, page, country, market, location and coordinates applied to the search. |
| `search_parameters.q` | string |  |
| `search_parameters.cc` | string |  |
| `search_parameters.lat` | null |  |
| `search_parameters.lon` | null |  |
| `search_parameters.mkt` | null |  |
| `search_parameters.num` | null |  |
| `search_parameters.page` | integer |  |
| `search_parameters.engine` | string |  |
| `search_parameters.location` | null |  |
| `search_parameters.bing_domain` | string |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Search |
|---|---|
| cURL (Bash) | [`search`](examples/curl/search.sh) |
| PHP | [`search`](examples/php/search.php) |
| C# | [`search`](examples/csharp/Search.cs) |
| Go | [`search`](examples/go/search.go) |
| Java | [`search`](examples/java/SearchExample.java) |
| Ruby | [`search`](examples/ruby/search.rb) |
| Node.js | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **SEO rank tracking** — Track positions of your pages and competitors on target keywords.
- **SERP monitoring** — Watch features, snippets and new entrants on strategic queries.
- **LLM grounding** — Feed AI agents and RAG pipelines with fresh search results.
- **Ad intelligence** — See who advertises on your keywords and with which messages.
- **Market research** — Map competitors, news and trends at scale.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Bing plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=bing-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Bing?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/bing/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=bing-scraper) for plans.

### What data does the Bing API return?

Each endpoint returns structured JSON: **Bing Search** — `pagination`, `pagination.next`, `pagination.current`, `pagination.other_pages`, `pagination.has_next_page`, `organic_results[]`.

### How do I paginate Bing results?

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

- [Brave Scraper API](https://github.com/piloterr/brave-scraper)
- [DuckDuckGo Scraper API](https://github.com/piloterr/duckduckgo-scraper)
- [Google Scraper API](https://github.com/piloterr/google-scraper)
- [Google Ads Transparency Scraper API](https://github.com/piloterr/googleadstransparency-scraper)
- [Yahoo Scraper API](https://github.com/piloterr/yahoo-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=bing-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=bing-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=bing-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=bing-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Bing is a trademark of its respective owner. This repository is not affiliated with or endorsed by Bing. Examples are released under the MIT license.</sub>

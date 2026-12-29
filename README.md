<p align="center">
  <a href="https://scrapfly.io/blog/posts/how-to-scrape-aliexpress"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="AliExpress Scraper for Python. Products, variants and reviews." width="100%">
  </picture></a>
</p>

# AliExpress Scraper for Python

Pass the listing URL to `scrape_product` for product details and variants. Use the product ID with `scrape_product_reviews` to collect reviews separately.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-aliexpress) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/aliexpress-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [aliexpress.py](aliexpress.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `find_aliexpress_products` | `url`, `max_pages` | None |
| `scrape_product` | `url` | None |
| `scrape_product_reviews` | `product_id` | `max_scrape_pages` |
| `scrape_search` | `url` | `max_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_product '{"url": "URL"}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_product`

```json
{
  "type": "object",
  "properties": {
    "info": {
      "type": "object",
      "properties": {
        "name": {"type": ["string", "null"]},
        "productId": {"type": "integer"},
        "link": {"type": "string"},
        "media": {"type": "array", "items": {"type": "string"}},
        "rate": {"type": ["integer", "null"]},
        "reviews": {"type": ["integer", "null"]},
        "soldCount": {"type": "integer"},
        "availableCount": {"type": ["integer", "null"]}
      }
    },
    "pricing": {
      "type": "object",
      "properties": {
        "priceCurrency": {"type": "string"},
        "price": {"type": ["number", "null"]},
        "originalPrice": {"type": "number"},
        "discount": {"type": "string"}
      }
    },
    "specifications": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "name": {"type": ["string", "null"]},
          "value": {"type": ["string", "null"]}
        }
      }
    },
    "faqs": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "question": {"type": ["string", "null"]},
          "answer": {"type": ["string", "null"]}
        }
      }
    },
    "delivery": {"type": ["string", "null"]}
  }
}
```

<details>
<summary><code>find_aliexpress_products</code> · productId, productDetailUrl, title, image</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "productId": {"type": "string"},
      "productDetailUrl": {"type": "string"},
      "title": {
        "type": "object",
        "properties": {"displayTitle": {"type": "string"}}
      },
      "image": {
        "type": "object",
        "properties": {
          "imgUrl": {"type": "string"},
          "imgWidth": {"type": "integer"},
          "imgHeight": {"type": "integer"},
          "imgType": {"type": "string"}
        }
      },
      "prices": {
        "type": "object",
        "properties": {
          "skuId": {"type": "string"},
          "pricesStyle": {"type": "string"},
          "builderType": {"type": "string"},
          "currencySymbol": {"type": "string"},
          "prefix": {"type": "string"},
          "originalPrice": {"type": "object"},
          "salePrice": {"type": "object"},
          "taxRate": {"type": "string"}
        }
      },
      "trade": {
        "type": "object",
        "properties": {"tradeDesc": {"type": "string"}}
      },
      "evaluation": {
        "type": "object",
        "properties": {"starRating": {"type": "number"}}
      }
    }
  }
}
```

</details>

<details>
<summary><code>scrape_product_reviews</code> · reviews, evaluation_stats</summary>

```json
{
  "type": "object",
  "properties": {
    "reviews": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "buyerFeedback": {"type": "string"},
          "buyerName": {"type": "string"},
          "buyerTranslationFeedback": {"type": "string"},
          "evalDate": {"type": "string"},
          "evaluationId": {"type": "integer"},
          "logistics": {"type": "string"}
        }
      }
    },
    "evaluation_stats": {
      "type": "object",
      "properties": {
        "evarageStar": {"type": "number"},
        "evarageStarRage": {"type": "number"},
        "fiveStarNum": {"type": "number"}
      }
    }
  }
}
```

</details>

<details>
<summary><code>scrape_search</code> · productId, productDetailUrl, title, image</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "productId": {"type": "string"},
      "productDetailUrl": {"type": "string"},
      "title": {
        "type": "object",
        "properties": {"displayTitle": {"type": "string"}}
      },
      "image": {
        "type": "object",
        "properties": {
          "imgUrl": {"type": "string"},
          "imgWidth": {"type": "integer"},
          "imgHeight": {"type": "integer"},
          "imgType": {"type": "string"}
        }
      },
      "prices": {
        "type": "object",
        "properties": {
          "skuId": {"type": "string"},
          "pricesStyle": {"type": "string"},
          "builderType": {"type": "string"},
          "currencySymbol": {"type": "string"},
          "prefix": {"type": "string"},
          "originalPrice": {"type": "object"},
          "salePrice": {"type": "object"},
          "taxRate": {"type": "string"},
          "singleDiscountPrice": {"type": "object"}
        }
      },
      "trade": {
        "type": "object",
        "properties": {"tradeDesc": {"type": "string"}}
      },
      "evaluation": {
        "type": "object",
        "properties": {"starRating": {"type": "number"}}
      }
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/aliexpress-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)

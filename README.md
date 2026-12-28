<p align="center">
  <a href="https://scrapfly.io/blog/posts/how-to-scrape-aliexpress"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="AliExpress Scraper for Python. Products, variants and reviews." width="100%">
  </picture></a>
</p>

# AliExpress Scraper for Python

Pass the listing URL to `scrape_product` for product details and variants. Use the product ID with `scrape_product_reviews` to collect reviews separately.

[Guide](https://scrapfly.io/blog/posts/how-to-scrape-aliexpress) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/aliexpress-scraper.md)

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

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/aliexpress-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)

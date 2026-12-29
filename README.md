<p align="center">
  <a href="https://scrapfly.io/scrapers/google-jobs"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Google Jobs Scraper for Python. Job listings and search." width="100%">
  </picture></a>
</p>

# Google Jobs Scraper for Python

Pass a role or job title to `scrape_jobs`. Use a separate query for each role you want to track.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-google-jobs) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/google-jobs-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [google_jobs.py](google_jobs.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_jobs` | `query`, `location` | `language`, `country_code`, `date_filter` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_jobs '{"query": "QUERY", "location": "LOCATION"}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

This JSON Schema lists common fields. A page may omit some of them.

### `scrape_jobs`

```json
{
  "type": "object",
  "properties": {
    "query": {"type": "string"},
    "location": {"type": "string"},
    "search_date": {"type": "string"},
    "jobs": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "title": {"type": "string"},
          "company": {"type": ["string", "null"]},
          "location": {"type": ["string", "null"]},
          "posted_date": {"type": ["string", "null"]},
          "schedule_type": {"type": ["string", "null"]},
          "salary_range": {"type": ["string", "null"]},
          "description": {"type": ["string", "null"]},
          "qualifications": {"type": "array", "items": {"type": "string"}},
          "source_board": {"type": ["string", "null"]},
          "application_url": {"type": ["string", "null"]},
          "job_id": {"type": ["string", "null"]}
        }
      }
    }
  }
}
```

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/google-jobs-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)

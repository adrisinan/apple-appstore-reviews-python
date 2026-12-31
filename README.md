# Apple App Store Reviews & ASO Scraper (Python, JavaScript & cURL)

Run the hosted [Apple App Store + Reviews Actor on Apify](https://apify.com/adrisin/apple-appstore-intel?utm_source=github&utm_medium=satellite_repo&utm_campaign=apple_appstore_reviews) from your browser without code, or integrate it with **Python**, **JavaScript** or **cURL** to extract paginated App Store customer reviews, keyword search results, app metadata and top charts across any storefront.

This repository provides runnable API examples, anonymized sample inputs/outputs (`JSON` and `CSV`) and a step-by-step no-code walkthrough without exposing private Actor source code.

## Pricing & $5 monthly free credit

- **Pay-Per-Event:** `$0.00005` one-time Actor start (256 MB–1 GB) + **`$0.001` per delivered app or review record** (`$1.00` per 1,000 records).
- **2-review smoke test** (`data/sample-input.json`): **`$0.00205`**.
- **100-review ASO batch:** **`$0.10005`**.
- Apify's Free plan includes **$5 in monthly prepaid usage** with no credit card required (unused credit expires each cycle). Only pushed records are billed; if a multi-page run fails mid-way, records already delivered remain in the dataset and remain billed.

## Sample output

See [`data/sample-output.json`](data/sample-output.json) and [`data/sample-output.csv`](data/sample-output.csv) (two anonymized review records from Apple's US storefront):

```json
{
  "recordType": "review",
  "id": "review:us:284882215:14860111222",
  "appId": "284882215",
  "reviewId": "14860111222",
  "author": "aso_researcher",
  "rating": 5,
  "version": "588.1.0",
  "title": "Much faster now",
  "content": "The 2026 redesign is smooth and the feed loads instantly."
}
```

## Run without code

Read the 2-minute walkthrough in [`docs/no-code-guide.md`](docs/no-code-guide.md) to run directly from the Apify web UI and export CSV or Excel.

## Quick start for developers

Set your token once (`export APIFY_TOKEN="apify_api_..."`) and run any of the three clients:

### Python (zero third-party dependencies)

```bash
python3 examples/python/run_actor.py
```

Writes `results-python.json` and `results-python.csv` using `data/sample-input.json`.

### JavaScript (Node 22+ native `fetch`)

```bash
node examples/javascript/run-actor.mjs
```

Writes `results-js.json` and `results-js.csv`.

### cURL

```bash
bash examples/curl/run-actor.sh
```

Writes `results-curl.json`.

# LinkedIn Email Scraper (Python + Apify)

Wrapper for the Apify Actor [`bhansalisoft/linkedin-email-scraper`](https://apify.com/bhansalisoft/linkedin-email-scraper). Pass search parameters, run the Actor, retrieve its dataset, and save records as JSON.

## Install

```bash
pip install -r requirements.txt
```

Set your Apify token as `APIFY_API_TOKEN` (do not commit it):

```cmd
set APIFY_API_TOKEN=YOUR_APIFY_API_TOKEN
```

PowerShell: `$env:APIFY_API_TOKEN="YOUR_APIFY_API_TOKEN"`  
Linux/macOS: `export APIFY_API_TOKEN="YOUR_APIFY_API_TOKEN"`

## Run

```bash
python linkedin_email_scraper.py --keyword "TestKeyword" --output emails.json
```

```bash
python linkedin_email_scraper.py --keyword "software engineer" --location "New York" --country www --email-type 0 --limit 100 --proxy --output output/emails.json
```

## Parameters

| Option | Default | Meaning |
|---|---|---|
| `--keyword` | Required | Actor `Keyword`. |
| `--location` | Empty | Optional Actor `location`. |
| `--social-network` | `linkedin.com/` | Actor `social_network`. |
| `--country` | `www` | Actor `Country` code. |
| `--email-type` | `0` | Actor `Email_Type` (`0` or `1`). |
| `--other-email-type` | Empty | Optional custom email type such as `@domain.com`. |
| `--limit` | `0` | Actor `Limit`; Actor input description says blank/0 means unlimited. |
| `--proxy` | Off | Enables `proxySettings.useApifyProxy`. |
| `--output` | Timestamped file | JSON destination. |

## Python usage

```python
import os
from linkedin_email_scraper import LinkedInEmailScraper

scraper = LinkedInEmailScraper(os.environ["APIFY_API_TOKEN"])
result = scraper.scrape(keyword="TestKeyword", limit="0", output_file="emails.json")
print(result["total_records"])
```

The JSON array preserves the Actor's returned fields. `scrape()` returns run/dataset IDs, dataset URL, record count, output path, and data.

For current field requirements and country codes, see the [Actor input schema](https://apify.com/bhansalisoft/linkedin-email-scraper/input-schema).

## Responsible use

Use only data you are authorized to access. Follow LinkedIn and Apify terms and applicable privacy/data-protection laws. Do not access private data or bypass access controls.

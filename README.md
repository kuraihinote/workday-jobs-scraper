# Workday Jobs Scraper — Python & Node.js examples

Get every job from any company careers site on Workday (`*.myworkdayjobs.com`), with full descriptions, all locations and exact posting dates — as JSON, CSV or Excel — by calling the **[Workday Jobs Scraper](https://apify.com/viable_crewel/workday-jobs-scraper)** on Apify from your own code.

This repository contains ready-to-run **Python** and **Node.js** examples. The scraper itself runs in the Apify cloud: no browser, proxies or servers to manage on your side.

[![Run on Apify](https://img.shields.io/badge/Run%20on-Apify-blue)](https://apify.com/viable_crewel/workday-jobs-scraper)

## What you can do with it

- Monitor Fortune 500 hiring (most use Workday)
- Build a job board from Workday career sites
- Daily feed of new jobs only (monitoring mode)
- Export Workday jobs to CSV / Excel

## Quick start (no code)

1. Open the Actor: **https://apify.com/viable_crewel/workday-jobs-scraper**
2. Click **Try for free** — the input is prefilled, so one click on **Start** shows real results in seconds.
3. Export the results as CSV, Excel or JSON.

## Quick start (code)

Get your API token at [console.apify.com/settings/integrations](https://console.apify.com/settings/integrations).

**Python** ([examples/python/run_actor.py](examples/python/run_actor.py))

```bash
cd examples/python
pip install -r requirements.txt
export APIFY_TOKEN=your_token   # Windows PowerShell: $env:APIFY_TOKEN="your_token"
python run_actor.py
```

**Node.js** ([examples/node/run_actor.mjs](examples/node/run_actor.mjs))

```bash
cd examples/node
npm install
export APIFY_TOKEN=your_token
node run_actor.mjs
```

**cURL** — run and get the results as CSV in one request:

```bash
curl -X POST "https://api.apify.com/v2/acts/viable_crewel~workday-jobs-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN&format=csv" \
  -H "Content-Type: application/json" \
  -d '{"startUrls": [{"url": "https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite"}], "maxJobsPerCompany": 100, "postedWithinDays": 7}'
```

## Example input

```json
{
    "startUrls": [
        {
            "url": "https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite"
        }
    ],
    "maxJobsPerCompany": 100,
    "postedWithinDays": 7
}
```

## Input reference

| Field | Type | Description |
|---|---|---|
| `startUrls` | array | Careers pages hosted on Workday, one per company, e.g. https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite. Any form works: with or without a locale (… |
| `searchText` | string | Optional. Same as typing into the search box on the careers site, e.g. "data engineer". Leave empty for all jobs. |
| `locationFilter` | array | Optional. Keep only jobs where any location contains one of these texts (case-insensitive), e.g. "Remote", "Germany", "Santa Clara". Multiple values = any of th… |
| `postedWithinDays` | integer | Optional. Keep only jobs posted in the last N days (0 = today only). Workday shows "Posted 30+ Days Ago" for older jobs, so for values above 30 keep "Include fu… |
| `includeDetails` | boolean | Fetch each job's page for the description (text + HTML), all locations, exact posting date, time type and more. Turn off for a faster, cheaper list of titles, l… |
| `maxJobsPerCompany` | integer | Stop after saving this many jobs for each company. Note: Workday itself only lists the first 2,000 jobs of a search; use keywords to narrow very large employers… |
| `onlyNewJobs` | boolean | Remember the job IDs saved for each company (in the named key-value store "workday-jobs-scraper-state" in your account) and output only jobs not seen in previou… |
| `maxConcurrency` | integer | How many requests to Workday run at once across all companies. The default is fast and polite; lower it if you see HTTP 429 warnings. |

## Example output (one record)

```json
{
  "company": "Salesforce",
  "title": "Senior Software Engineer",
  "jobId": "JR123456",
  "jobReqId": "JR123456",
  "url": "https://salesforce.wd12.myworkdayjobs.com/External_Career_Site/job/India---Bangalore/Senior-Software-Engineer_JR123456",
  "location": "India - Bangalore",
  "locations": [
    "India - Bangalore",
    "India - Hyderabad"
  ],
  "locationsCount": 2,
  "country": "India",
  "countryCode": "IN",
  "remoteType": "Office Tech-Flexible",
  "timeType": "Full time",
  "postedOn": "Posted 3 Days Ago",
  "postedDate": "2026-12-03",
  "postedDateIsEstimate": false,
  "description": "About the role\n\nYou will build ...\n\n• 5+ years of ...",
  "descriptionHtml": "<p>About the role</p>...",
  "canApply": true,
  "detailsFetched": true,
  "hiringEntity": "salesforce.com India Pvt Ltd",
  "workdayTenant": "salesforce",
  "workdaySite": "External_Career_Site",
  "careersUrl": "https://salesforce.wd12.myworkdayjobs.com/External_Career_Site",
  "scrapedAt": "2026-12-06T17:45:02+00:00"
}
```

## n8n workflow

Ready-to-import n8n workflow using the official Apify node (`@apify/n8n-nodes-apify`):

- [Workday jobs to Google Sheets daily](workflows/n8n/workday-jobs-to-google-sheets.json)

In n8n: **Workflows > Import from file**, add your Apify API credential, then follow the sticky note. No keys are stored in the file.

## Make scenario

Make blueprint (Apify "Watch Actor Runs" > "Get Dataset Items" > Google Sheets "Add a Row"):

- [workday-jobs-scraper.blueprint.json](workflows/make/workday-jobs-scraper.blueprint.json)

In Make: create a scenario, then **... > Import Blueprint**, pick the file, connect your own Apify and Google accounts and choose the sheet. No keys are stored in the file.

## Pricing

Pay per result: **$2.50 per 1,000 jobs**, plus a tiny start fee. No subscription; failed sources cost nothing. New Apify accounts get free monthly credit to try it.

## More

- Full documentation and live runs: **https://apify.com/viable_crewel/workday-jobs-scraper**
- Works with n8n, Make, Zapier, Google Sheets, webhooks and the Apify MCP server for AI agents.
- Issues with the scraper itself: open an issue on the [Actor page](https://apify.com/viable_crewel/workday-jobs-scraper/issues).

## License

The example code in this repository is MIT licensed.

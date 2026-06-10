[Construction Contractor Leads](https://apify.com/sleek_waveform/construction-contractor-leads?fpr=data)

Extract licensed contractor data from public state contractor licensing boards. Get structured lead data including business names, license details, classifications, contact information, and bond amounts from official government sources.

## What does Contractor Leads Scraper do?

Contractor Leads Scraper will enable you to get more data from [contractor licensing boards](https://www.cslb.ca.gov) than searching each state website manually. It queries public state licensing board databases in bulk and returns structured, CRM-ready contractor records.

Contractor Leads Scraper can scrape:

- Contractor names, business names, and license numbers
- License types, classifications, and current status
- Full addresses, phone numbers, and contact details
- License issue dates and expiration dates
- Bond amounts and insurance information
- Direct source URLs back to the official licensing board record

## Why scrape contractor licensing boards?

State contractor licensing boards maintain public databases of every licensed contractor in their jurisdiction — millions of records across the US. This is high-quality, government-verified lead data for the $1.8 trillion US construction industry.

Here are just some of the ways you could use that data:

- **Building material sales** — find licensed contractors in target cities to sell products and services
- **Insurance prospecting** — identify active contractors who need liability and bond coverage
- **Subcontractor recruitment** — source licensed specialty contractors (electrical, plumbing, HVAC) by region
- **Compliance verification** — verify contractor license status and expiration dates in bulk
- **Real estate development** — build a vetted contractor shortlist for upcoming projects

If you would like more inspiration, check out our [industry pages](https://apify.com/industries).

## How to scrape contractor licensing boards

1. Click on Try for free.
2. Select a state (e.g., CA), choose a license type, and optionally enter a city or search query.
3. Set `activeOnly` to `true` if you only want currently licensed contractors.
4. Click on Run.
5. When Contractor Leads Scraper has finished, preview or download your data from the Dataset tab.

## How much will it cost to scrape contractor licensing boards?

Apify gives you $5 free usage credits every month on the [Apify Free plan](https://apify.com/pricing). Contractor Leads Scraper runs on 512 MB RAM. TX and NY use direct API access (no browser overhead), so those states are significantly faster and cheaper. Expect around **200–500 contractor leads** per $5 for CA/FL, and **500–2000** for TX/NY depending on filters.

For larger prospecting campaigns, grab an Apify subscription. We recommend our [$49/month Personal plan](https://apify.com/pricing) — you can pull **thousands of contractor leads** every month!

Or scale to **50,000+ contractor leads** for $499 with the [Team plan](https://apify.com/pricing)!

## Input parameters

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `state` | string | `"CA"` | State licensing board to search (`CA`, `FL`, `TX`, `NY`) |
| `licenseType` | string | `"all"` | Filter by type: `general`, `electrical`, `plumbing`, `hvac`, `roofing`, or `all` |
| `searchQuery` | string | — | Business name or license number (5–8 digits) to search for |
| `city` | string | — | Filter results by city (e.g., `"Los Angeles"`) |
| `activeOnly` | boolean | `true` | Only return contractors with active licenses |
| `maxResults` | integer | 50 | Maximum contractor records to return (1–1000) |
| `outputFormat` | string | `"json"` | Output format: `json` (default dataset) or `csv` (saves `output.csv` to key-value store) |

## Output / Results

Each contractor licensing board result is returned as a JSON object:

```
{
  "name": "John Smith",
  "businessName": "Smith Electrical Services Inc",
  "licenseNumber": "1045782",
  "licenseType": "Electrical",
  "status": "Active",
  "city": "Los Angeles",
  "state": "CA",
  "address": "1234 Main St, Los Angeles, CA 90012",
  "phone": "(213) 555-0147",
  "issueDate": "2018-03-15",
  "expirationDate": "2026-03-15",
  "classifications": ["C-10 Electrical"],
  "bondAmount": "$25,000",
  "sourceUrl": "https://www.cslb.ca.gov/OnlineServices/CheckLicenseII/LicenseDetail.aspx?LicNum=1045782"
}
```

## Supported states

| State | Board | Source | Status |
| --- | --- | --- | --- |
| CA | Contractors State License Board (CSLB) | Master License Data export (~242k licenses, refreshed daily) | ✅ Implemented |
| FL | DBPR Construction Industry Licensing | Search form (Playwright) | ✅ Implemented |
| TX | TDLR Licensed Contractors | Socrata Open Data API | ✅ Implemented |
| NY | NYC DOB Licensed Contractors | Open Data API | ✅ Implemented |

## Tips for scraping contractor licensing boards

- **Combine `city` + `licenseType`** for targeted prospecting (e.g., all active plumbing contractors in San Luis Obispo). For California, this uses CSLB's official statewide Master License Data export — every active CA contractor is matched against your filters, so the result set is exact rather than sampled.
- **Search by business name** by setting `searchQuery` to a name fragment (e.g., `searchQuery: "Smith"` returns every active contractor whose business name contains "Smith").
- **Direct license-number lookup** when you already know the number — pass it via `searchQuery` (e.g. `"1006773"`).
- **Set `outputFormat` to `csv`** to get a ready-to-import CSV file in the key-value store — perfect for CRM imports and spreadsheet workflows.
- **Schedule monthly runs** to catch new licenses and track expiration dates for renewal outreach.

## Is it legal to scrape contractor licensing boards?

This actor scrapes publicly available government contractor licensing databases. All data is public record maintained by state agencies and freely accessible to any member of the public. No login, authentication, or terms-of-service bypass is involved.

Note that personal data is protected by GDPR in the European Union and by other regulations around the world. You should not scrape personal data unless you have a legitimate reason to do so. If you're unsure whether your reason is legitimate, consult your lawyers. We also recommend that you read our blog post: [is web scraping legal?](https://blog.apify.com/is-web-scraping-legal/)

## Webhook Integration

Pass an optional `webhookUrl` in the input to receive a POST notification when the run finishes:

```
{
  "webhookUrl": "https://your-server.com/webhook"
}
```

**Payload sent by Apify:**

```
{
  "eventType": "ACTOR.RUN.SUCCEEDED",
  "eventData": { "actorId": "...", "actorRunId": "..." },
  "resource": { "id": "...", "status": "SUCCEEDED", "defaultDatasetId": "..." }
}
```

The webhook fires on `SUCCEEDED`, `FAILED`, `TIMED_OUT`, and `ABORTED` events.
Use it to trigger downstream pipelines, Zapier, Make.com, or any HTTP endpoint.
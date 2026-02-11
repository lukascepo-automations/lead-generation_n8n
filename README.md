# Lead Generation

Automated lead generation pipelines — LinkedIn prospect enrichment with AI-generated outreach, and Google search-based company discovery from ICP targeting sheets.

## What It Does

- Scrapes LinkedIn profiles using LinkFinder AI (no LinkedIn login required)
- Enriches prospect data with company info, job title, education, email
- AI generates personalized B2B outreach opening lines per prospect
- Google search-based lead discovery from ICP (Ideal Customer Profile) sheets
- Logs all enriched leads to Google Sheets for CRM use

## Architecture

```
--- LinkedIn Prospect Enrichment ---

Chat Trigger (keyword input)
    |
Search API (find LinkedIn profiles)
    |
Split Out (individual profiles)
    |
Profile Scraper (LinkFinder AI)
    |
If (has email?)
    |
Company URL Lookup (LinkFinder AI)
    |
Company Scraper (LinkFinder AI)
    |
AI Agent (GPT-5-pro) -> Personalized opener
    |
Google Sheets (enriched prospect log)


--- Google Leads Generation ---

Schedule Trigger (daily)
    |
ICP Sheets (read target criteria)
    |
Build Search Query (Code)
    |
Google Search API (Scrapeless)
    |
Parse Results (Code)
    |
Google Sheets (append leads)
```

## Workflows

| File | Description | Nodes |
|------|-------------|-------|
| `LinkedIn_Prospect_Enrichment.json` | LinkedIn profile scraping, company enrichment, AI personalized outreach, Google Sheets logging | 10 |
| `Google_Leads_Generation.json` | ICP-based Google search lead discovery with scheduled automation | 6 |

## Tech Stack

- **n8n** -- workflow automation
- **LinkFinder AI** -- LinkedIn profile and company scraping API
- **OpenAI GPT-5-pro** -- personalized outreach generation
- **Scrapeless API** -- Google Search scraping
- **Google Sheets** -- ICP targeting input + lead output

## Key Features

- **No LinkedIn login required** -- uses LinkFinder AI API for scraping
- **Batch processing** -- rate-limited API calls with configurable intervals
- **AI personalization** -- GPT-generated opening lines based on prospect + company data
- **ICP-driven discovery** -- reads target verticals, countries, employee ranges from Google Sheets
- **Scheduled automation** -- daily Google search runs on schedule trigger

## Required Credentials

| Credential | Purpose |
|------------|---------|
| LinkFinder AI API key | LinkedIn profile and company scraping |
| OpenAI API | GPT-5-pro for outreach personalization |
| Scrapeless API token | Google Search scraping |
| Google Sheets OAuth2 | ICP input + lead output storage |

## Setup

1. **Import workflows** -- import both `.json` files into your n8n instance
2. **Configure credentials** -- set up all credentials listed above
3. **Set up Google Sheets** -- create an ICP targets sheet (vertical, country, min/max employees, notes) and a results sheet
4. **Configure LinkFinder AI** -- add your API key to the Authorization headers
5. **Configure Scrapeless** -- add your API token to the x-api-token header
6. **Test LinkedIn enrichment** -- open the chat trigger and send a search keyword
7. **Activate Google Leads** -- enable the schedule trigger for daily lead generation

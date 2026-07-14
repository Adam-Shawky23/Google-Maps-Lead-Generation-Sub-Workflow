![Google Maps Lead Generation](assets/banner.png)

# Google Maps Lead Generation (Phone + Email)

A reusable **sub-workflow** that takes a single search query (e.g. "barbershops in Zamalek Cairo") and returns a clean list of real local businesses with name, address, phone, website, and — where discoverable — a verified email address, appended straight to a Google Sheet. Built as a callable building block (`Execute Workflow Trigger`) rather than a one-off script, so any outreach pipeline can source fresh leads from it on demand.

> This repo contains a **sanitized version** of a real internal automation. A live Google Places API key, a live ScraperAPI key, and a Google Sheet ID have been removed or replaced with placeholders. See [Setup](#setup) to run your own copy.

## Why this is a sub-workflow, not a standalone one

Lead sourcing is a need shared by every cold-outreach pipeline in this portfolio ([email](../apify-cold-email-lead-gen), [WhatsApp](../cold-whatsapp-icebreaker), [the refined email system](../cold-email-icebreaker-system)) — but the *sourcing* method (Google Maps, in this case) and the *outreach* method (email, WhatsApp, whatever) are genuinely separate concerns. Building this as an `Execute Workflow Trigger` sub-workflow means any parent pipeline can call it with a query and get leads back, without duplicating the Places API + scraping + email-extraction logic in every campaign.

## How it works, end to end

1. **A parent workflow calls this one**, passing a natural-language search query.
2. **Google's Places API (Text Search) is queried**, with pagination handled automatically to pull every result page for that query, not just the first 20.
3. **Results are filtered to `OPERATIONAL` businesses only** — no permanently-closed listings.
4. **For each business with a website:** the site is scraped via ScraperAPI, and a **custom email-extraction regex** pulls any email addresses from the raw HTML — filtered through a blacklist of common false positives (`your@email.com`, `example@mail.com`, image/document file extensions that regex email-matching often mistakes for addresses, tracking-script domains like `sentry.wixpress.com`).
5. **For businesses without a website:** the pipeline skips straight to using just the Places data (name, phone, address) — a website-less local business is still a usable lead.
6. **A throttled loop** processes businesses one at a time to stay within API rate limits.
7. **Results are normalized and merged**: a name, address, phone number (prefixed to preserve formatting when it lands in a spreadsheet), website, and a de-duplicated, lowercased, comma-joined email list.
8. **Each finished lead is appended to a Google Sheet.**

## The email-extraction detail worth noting

Naively regex-matching `[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}` against a raw webpage catches a lot of garbage: placeholder addresses left in templates, tracking-pixel domains, and filenames that happen to contain an `@`. This workflow's extraction step explicitly filters all of that out before an email is considered valid — the difference between a lead list you can actually use and one full of noise.

## Architecture

```mermaid
flowchart TD
    PARENT[Parent workflow] -->|query| TRIG[Execute Workflow Trigger]
    TRIG --> SEARCH[Google Places API<br/>Text Search + pagination]
    SEARCH --> SPLIT[Split into individual businesses]
    SPLIT --> FILTER[Filter: OPERATIONAL only]
    FILTER --> LOOP[Loop Over Items]
    LOOP --> HASWEB{Has website?}

    HASWEB -->|yes| SCRAPE[Scrape via ScraperAPI]
    SCRAPE --> EXTRACT[Extract + validate emails<br/>blacklist false positives]
    HASWEB -->|no| SKIP[Use Places data only]

    EXTRACT --> MERGE[Merge + Normalize]
    SKIP --> MERGE
    MERGE --> SHEET[(Append to Google Sheet)]
```

## Tech stack

| Layer | Tool |
|---|---|
| Orchestration | [n8n](https://n8n.io) (self-hosted workflow automation, as a callable sub-workflow) |
| Business search | Google Places API (Text Search) |
| Website scraping | [ScraperAPI](https://www.scraperapi.com) |
| Data store | Google Sheets |
| Logic | n8n Code nodes for email regex extraction, validation, and normalization |

## Setup

This workflow is built for [n8n](https://n8n.io) (Cloud or self-hosted), designed to be called from another workflow.

1. Import [`workflows/google-maps-lead-generation.json`](workflows/google-maps-lead-generation.json) into your n8n instance (**Workflows → Import from File**).
2. Get a [Google Places API](https://developers.google.com/maps/documentation/places/web-service/text-search) key (restrict it to the Places API and your server, not left unrestricted) and set it in the "Search Google Maps with query" node.
3. Get a [ScraperAPI](https://www.scraperapi.com) key and set it in the "HTTP Request" node — ideally via an n8n credential rather than a raw URL parameter.
4. Point the "Append row in sheet" node at your own Google Sheet.
5. From another workflow, add an "Execute Workflow" node pointing at this one, passing `{ query: "your search text" }`.

## Screenshot

![Workflow overview in n8n](assets/workflow-overview.png)

## Notes

- This is a sanitized export of a real internal tool — two live API keys and a sheet ID were found and removed during sanitization.
- The pinned test data (a real batch of barbershop/salon search queries across Cairo neighborhoods) is left intact — it's realistic, non-sensitive sample input, useful for understanding how the workflow is actually used.

# Shopify App Store Scraper & Unofficial API (Python, Node.js, MCP)

[Run Shopify App Store & Developer Leads Scraper on Apify](https://apify.com/evpp/shopify-app-store-leads) to export Shopify App Store data as clean JSON, CSV, Excel, or an API feed. This repository is a developer quick-start kit with working Python and Node.js clients, an MCP configuration, a real sample dataset, and an n8n automation template.

[![Run on Apify](https://img.shields.io/badge/Run%20on-Apify-orange)](https://apify.com/evpp/shopify-app-store-leads)

[Open the documentation and crawlable sample explorer](https://intius.github.io/evp-labs-data-extractors/actors/shopify-app-store-leads/) for quick inputs, integration links, real sample rows, and ready-made task examples.

## Why use this Shopify App Store scraper?

- Export Shopify App Store data without building or maintaining a custom scraper
- Get flat, schema documented JSON ready for analytics, lead generation, market research, and AI agents
- Run manually, on a schedule, through the Apify API, or through MCP compatible AI tools
- Use the included 25+ row sample dataset to prototype before running the live Actor

Built for B2B lead generation teams, market researchers, growth operators, AI workflow builders.

## Quick start on Apify

Open [https://apify.com/evpp/shopify-app-store-leads](https://apify.com/evpp/shopify-app-store-leads) and use this input:

```json
{
  "query": "reviews",
  "enrichDetails": true,
  "maxItems": 10
}
```

## Python

```bash
pip install -r requirements.txt
export APIFY_TOKEN=your_apify_token
python python/run.py
```

On Windows PowerShell, use `$env:APIFY_TOKEN="your_apify_token"` instead of `export`.

## Node.js

```bash
npm install
export APIFY_TOKEN=your_apify_token
node node/run.mjs
```

## MCP and AI agents

Add the hosted Apify MCP server from `mcp-config.json` to your MCP client:

```json
{
  "mcpServers": {
    "apify": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=evpp/shopify-app-store-leads"
    }
  }
}
```

Then ask your agent to run `evpp/shopify-app-store-leads`, inspect the output schema, or export the latest dataset. The direct MCP URL is `https://mcp.apify.com/?tools=evpp/shopify-app-store-leads`.

For multi-source public data agents, use the [EVP Public Data MCP server](https://github.com/intius/evp-public-data-mcp). It is published in the Official MCP Registry as `io.github.intius/evp-public-data-mcp` and is also available as a one-click Claude Desktop MCPB release.

## n8n automation

Import `n8n-workflow.json` into n8n, select your Apify credential, replace the webhook placeholder, and activate the schedule. The workflow runs the Actor every morning and posts fresh dataset items to your webhook.

## Output schema

| Field | Type | Description |
|---|---|---|
| `appSlug` | string | Shopify app slug |
| `name` | string | App name |
| `url` | string | Shopify App Store URL |
| `tagline` | string | Short app tagline |
| `developerName` | string | Developer or partner name |
| `developerUrl` | string | Developer website |
| `supportEmail` | string | Public support email |
| `rating` | number | Average rating |
| `reviewCount` | integer | Review count |
| `pricingTier` | string | Free, paid, free trial or plan summary |
| `launchDate` | string | App launch date when listed |
| `category` | string | Category or search context |
| `description` | string | Short description excerpt |
| `iconUrl` | string | App icon URL |

## Real sample output

The first sanitized row from the included sample dataset:

```json
{
  "appSlug": "ig-fb-shoppable-comments",
  "name": "MetaShop: Instagram & Facebook",
  "url": "https://apps.shopify.com/ig-fb-shoppable-comments",
  "rating": 5,
  "iconUrl": "https://cdn.shopify.com/app-store/listing_images/8e8441083ae5c01135532ef353b66ac0/icon/CL6ahe35opEDEAE=.png",
  "category": "category:marketing",
  "tagline": "Facebook & Instagram Shoppable post, auto post and post planner/scheduler for Instagram, Facebook, X and Pinterest.",
  "developerName": "DolphinSuite",
  "developerUrl": "https://metashop.dolphinsuite.com/app-pages/metashop",
  "reviewCount": 749,
  "pricingTier": "Free plan available",
  "launchDate": "July 1, 2022",
  "description": "Facebook & Instagram Shoppable post, auto post and post planner/scheduler for Instagram, Facebook, X and Pinterest."
}
```

## Files in this kit

| File | Purpose |
|---|---|
| `python/run.py` | Working Python Apify API example |
| `node/run.mjs` | Working Node.js Apify API example |
| `mcp-config.json` | MCP server configuration for AI agents |
| `sample-output.json` | First five sanitized sample rows |
| `dataset-snapshot.csv` | 25+ row evaluation snapshot |
| `DATASET_CARD.md` | Dataset documentation and provenance |
| `n8n-workflow.json` | Scheduled n8n automation template |

## Fresh data

This repository contains a static evaluation sample. For current data, run the live Actor: https://apify.com/evpp/shopify-app-store-leads

## Responsible use

The Actor reads public data from `apps.shopify.com`. Review the source site's terms and applicable privacy rules before production use.

# n8n Automation Portfolio Piece

## Overview
Production-ready n8n workflows showcasing automation patterns for common business needs: Notion sync, Google Sheets integration, webhook handling, and social media automation.

## Workflows Included

### 1. Notion ↔ Discord Sync (`notion-discord/workflow.json`)
**Use Case**: Sync Notion database changes to Discord channel
- **Trigger**: Notion database item created/updated
- **Actions**: 
  - Format rich embed with properties
  - Send to Discord channel via webhook
  - Update Notion with Discord message ID (for edits)
- **Features**: Deduplication, rich embeds, property mapping

### 2. Notion ↔ Google Sheets Sync (`notion-sheets/workflow.json`)
**Use Case**: Two-way sync between Notion database and Google Sheets
- **Trigger**: Scheduled (every 15 min) + webhook for real-time
- **Actions**:
  - Fetch Notion database
  - Compare with Sheets (hash-based diff)
  - Upsert changed rows
  - Handle schema changes
- **Features**: Incremental sync, conflict resolution, schema drift handling

### 3. Twitter Scraper → Notion (`twitter-scraper/workflow.json`)
**Use Case**: Scrape Twitter/X search results → Notion database
- **Trigger**: Scheduled (hourly) + manual webhook
- **Actions**:
  - HTTP Request to Twitter API (or Apify/ScraperAPI)
  - Parse and normalize tweets
  - Deduplicate by tweet ID
  - Create Notion pages with rich content
- **Features**: Rate limit handling, media download, thread unrolling

### 4. Universal Webhook Handler (`webhook-handler/workflow.json`)
**Use Case**: Generic webhook receiver with routing, validation, and retry
- **Trigger**: Webhook (any HTTP POST)
- **Actions**:
  - Validate signature (HMAC)
  - Route by header/path
  - Transform payload
  - Queue to RabbitMQ/Redis/Notion/Sheets
  - Retry with exponential backoff
- **Features**: Dead letter queue, idempotency keys, logging

## Quick Start (n8n Cloud/Self-hosted)
```bash
# Import workflows in n8n UI: Workflows → Import
# Or via CLI:
n8n import:workflow --input=notion-discord/workflow.json
n8n import:workflow --input=notion-sheets/workflow.json
n8n import:workflow --input=twitter-scraper/workflow.json
n8n import:workflow --input=webhook-handler/workflow.json
```

## Configuration Required
Each workflow needs credentials configured in n8n:
- Notion API token
- Discord webhook URL
- Google Sheets OAuth2
- Twitter API / Apify token
- Webhook secret keys

## Portfolio Talking Points
- **Production patterns**: Error handling, retries, idempotency, dead letter queues
- **Data transformation**: Code nodes for complex mapping, Set nodes for simple
- **Trigger patterns**: Scheduled, webhook, manual, cron
- **Credentials management**: n8n credential store (encrypted)
- **Scalability**: Queue mode, webhook workers, horizontal scaling
- **Monitoring**: Execution logs, error workflows, webhook delivery tracking
- **Version control**: Workflow JSON in Git, CI/CD with n8n CLI

## Deployment Notes
- **n8n Cloud**: Import JSON, add credentials, activate
- **Self-hosted**: Docker Compose included in `DEPLOYMENT.md`
- **Queue mode**: Redis + worker containers for production
- **Webhooks**: Tunnel (ngrok/cloudflared) for local dev
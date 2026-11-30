# Product Hunt Daily Startup Launches Atom Feed — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://www.producthunt.com/feed` in seconds — with **zero headless browser overhead** (`xml-feed` engine) and **Pay-Per-Event** pricing (`$0.005` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/producthunt-frontpage-rss
- **Apify Actor ID:** `furkan_orbeyi/producthunt-frontpage-rss`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-producthunt-frontpage-rss": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/producthunt-frontpage-rss"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "title": "Parallel AI for Google Ads",
  "link": "https://www.producthunt.com/products/parallel-4",
  "updated": "2026-11-30T11:01:02-08:00",
  "summary": "",
  "_sourceUrl": "https://www.producthunt.com/feed",
  "_extractedAt": "2026-11-30T20:25:14.810Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~producthunt-frontpage-rss/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```

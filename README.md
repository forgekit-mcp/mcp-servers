# ForgeKit Hosted MCP Servers (Streamable HTTP)

Production, zero-install **Model Context Protocol (MCP)** servers hosted on **Apify Standby** for Claude Desktop, Cursor, VS Code, Windsurf, and custom AI agents.

Every server speaks **Streamable HTTP / JSON-RPC 2.0** and uses **Pay-Per-Event** billing via your Apify account (Apify's free plan includes **$5/mo free credits** — no credit card required to start).

## Hosted MCP Servers

| Server | Streamable HTTP Endpoint | Tools | Pay-Per-Event Pricing | Apify Store |
|---|---|---|---|---|
| **YouTube Transcript & Chapters MCP** | `https://forgekit--youtube-transcript-metadata-scraper.apify.actor/mcp` | `get_youtube_transcript`, `search_youtube_videos`, `batch_youtube_transcripts` | $4/1K transcripts ($0 when captions unavailable) | [Open on Apify](https://apify.com/forgekit/youtube-transcript-metadata-scraper) |
| **YouTube Comments & Question Miner MCP** | `https://forgekit--youtube-comments-question-miner-scraper.apify.actor/mcp` | `get_youtube_comments`, `mine_youtube_questions` | $0.50/1K comments | [Open on Apify](https://apify.com/forgekit/youtube-comments-question-miner-scraper) |
| **Local Business Leads & Verified Email MCP** | `https://forgekit--local-business-leads-email-scraper.apify.actor/mcp` | `find_local_business_leads` | $2/1K leads | [Open on Apify](https://apify.com/forgekit/local-business-leads-email-scraper) |
| **Website Contact, Email & Social Scraper MCP** | `https://forgekit--website-contact-email-phone-extractor.apify.actor/mcp` | `extract_website_contacts`, `extract_contacts_batch` | $2/1K domains | [Open on Apify](https://apify.com/forgekit/website-contact-email-phone-extractor) |
| **Shopify Storefront Products & Price Monitor MCP** | `https://forgekit--shopify-storefront-products-monitor.apify.actor/mcp` | `fetch_shopify_store_catalog`, `lookup_shopify_product`, `diff_shopify_catalog_snapshot` | $0.50/1K products | [Open on Apify](https://apify.com/forgekit/shopify-storefront-products-monitor) |
| **Web to RAG Markdown Scraper MCP** | `https://forgekit--web-to-rag-markdown-extractor.apify.actor/mcp` | `fetch_url_markdown`, `batch_fetch_markdown` | $1/1K pages | [Open on Apify](https://apify.com/forgekit/web-to-rag-markdown-extractor) |

## Quickstart (Claude Desktop, Cursor, VS Code)

1. Get your free Apify API token from [console.apify.com/settings/integrations](https://console.apify.com/settings/integrations).
2. Add any ForgeKit server to your MCP client config:

```json
{
  "mcpServers": {
    "forgekit-youtube-transcripts": {
      "url": "https://forgekit--youtube-transcript-metadata-scraper.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "forgekit-youtube-comments": {
      "url": "https://forgekit--youtube-comments-question-miner-scraper.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "forgekit-local-leads": {
      "url": "https://forgekit--local-business-leads-email-scraper.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "forgekit-website-contacts": {
      "url": "https://forgekit--website-contact-email-phone-extractor.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "forgekit-shopify-monitor": {
      "url": "https://forgekit--shopify-storefront-products-monitor.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    },
    "forgekit-web-to-rag": {
      "url": "https://forgekit--web-to-rag-markdown-extractor.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

## Full Portfolio

Browse all 55+ ForgeKit scrapers and data APIs at [apify.com/forgekit](https://apify.com/forgekit).

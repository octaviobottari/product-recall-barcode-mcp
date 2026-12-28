# Global Product Recall & Barcode Shield MCP Server (EU + US 3-in-1)

[![AgentGrid Product Recall Monitor MCP connector](https://glama.ai/mcp/connectors/actor.apify.agentgrid--product-recall-barcode-mcp/product-recall-and-ean-barcode-monitor-mcp-api/badges/score.svg)](https://glama.ai/mcp/connectors/actor.apify.agentgrid--product-recall-barcode-mcp/product-recall-and-ean-barcode-monitor-mcp-api)

Hosted, zero-browser, read-only **Model Context Protocol (MCP)** server checking EAN-8, UPC-A, EAN-13, and GTIN-14 barcodes and inventory SKUs across **three official government safety registries simultaneously**: **EU RappelConso v2**, **US CPSC**, and **US openFDA Food Enforcement**.

- **Apify Store Listing:** [https://apify.com/agentgrid/product-recall-barcode-mcp](https://apify.com/agentgrid/product-recall-barcode-mcp)
- **Hosted Endpoint:** `https://agentgrid--product-recall-barcode-mcp.apify.actor/mcp`
- **Free n8n Workflow Included:** [`n8n-template.json`](./n8n-template.json)

---

## Connect in 30 Seconds

### Claude Desktop / Cursor (`mcp.json`)
```json
{
  "mcpServers": {
    "product-recall-barcode": {
      "url": "https://agentgrid--product-recall-barcode-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_TOKEN>"
      }
    }
  }
}
```

### n8n / HTTP (`POST /mcp`)
Import [`n8n-template.json`](./n8n-template.json) or call the endpoint directly:
```bash
curl -X POST "https://agentgrid--product-recall-barcode-mcp.apify.actor/mcp" \
  -H "Authorization: Bearer <YOUR_APIFY_TOKEN>" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"check_barcode_recalls","arguments":{"barcodes":["3760048992343"]}}}'
```

---

## Available MCP Tools & Pricing

Pure Pay-Per-Event pricing on Apify Store (`$0.00` on invalid barcodes or upstream failures; Bronze 10% / Silver 20% / Gold 30% volume discounts):

| Tool | Description | Price / 1,000 |
| :--- | :--- | :---: |
| `check_barcode_recalls` | Batch-check up to 25 EAN/GTIN/UPC barcodes across EU + US registries | **$4.00** |
| `search_recalls` | Search normalized recalls by brand, keyword, and publication date | **$4.00** |
| `get_new_recalls_since` | Incremental daily feed returning only unseen recall alerts | **$5.00** |
| `assess_sku_risk_summary` | Returns `QUARANTINE` / `INSPECT` / `CLEAR` verdicts for up to 15 SKUs | **$6.00** |

---

> **Note:** This repository provides the public MCP configuration, Smithery/Glama metadata, and free n8n workflow template pointing to the hosted `agentgrid` server on Apify Store. Proprietary server source code is not included here.

## License
MIT

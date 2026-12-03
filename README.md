# Samuel Godran

Independent software publisher & B2B automation builder based in **Paris, France** (EI · SIREN `105299440`).
Building **zero-proxy Open Data APIs**, **Model Context Protocol (MCP) servers**, **privacy & compliance tools**, and **B2B workflow apps**.

[![GovData API](https://img.shields.io/badge/Catalog-govdata--api.com-0ea5e9?style=flat-square)](https://govdata-api.com)
[![Apify Store](https://img.shields.io/badge/Apify%20Store-10%2F10%20LIVE-10b981?style=flat-square)](https://apify.com/govdata-api)
[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.govdata--api%2Fopen--data-7c3aed?style=flat-square)](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.govdata-api)
[![Glama MCP](https://glama.ai/mcp/connectors/com.govdata-api/open-data/badges/score.svg)](https://glama.ai/mcp/connectors/com.govdata-api/open-data)
[![Dirigeant Serein](https://img.shields.io/badge/Privacy%20%26%20Compliance-dirigeant--serein.fr-1d4ed8?style=flat-square)](https://dirigeant-serein.fr)

---

## Featured Products

### [GovData API](https://govdata-api.com) — France & EU Official Government Open Data Suite
**10 production zero-proxy Apify Actors** (`256 MB` RAM, Pay-Per-Event `$2.001–$5.002 / 1,000` items) + **Hosted Remote MCP Server** (`https://govdata-api.com/mcp`, `v1.1.0`, 11 typed tools, zero-key live previews).

| # | Actor (`apify.com/govdata-api`) | Official Upstream Source | Pricing / 1k |
|---|---|---|---|
| 1 | [`eu-ted-public-tenders`](https://apify.com/govdata-api/eu-ted-public-tenders) | EU Publications Office — TED Search API v3 (27+ countries) | `$2.501` |
| 2 | [`sirene-fr-company-enricher`](https://apify.com/govdata-api/sirene-fr-company-enricher) | DINUM / INSEE SIRENE & INPI RNE | `$2.001` |
| 3 | [`bodacc-fr-insolvency-radar`](https://apify.com/govdata-api/bodacc-fr-insolvency-radar) | DILA / BODACC (51M+ commercial court filings) | `$3.001` |
| 4 | [`boamp-fr-public-tenders`](https://apify.com/govdata-api/boamp-fr-public-tenders) | DILA / BOAMP (1.7M+ public procurement notices) | `$3.001` |
| 5 | [`decp-fr-awarded-contracts`](https://apify.com/govdata-api/decp-fr-awarded-contracts) | French Ministry of Economy — DECP 2022+ renewals | `$4.001` |
| 6 | [`fr-ma-transmission-financials`](https://apify.com/govdata-api/fr-ma-transmission-financials) | INPI BCE (6.81M financials) + SIRENE/RNE director ages | `$5.002` |
| 7 | [`ademe-fr-dpe-energy-leads`](https://apify.com/govdata-api/ademe-fr-dpe-energy-leads) | ADEME Observatoire DPE (`dpe03existant`, F/G leads) | `$3.001` |
| 8 | [`ademe-fr-rge-contractors`](https://apify.com/govdata-api/ademe-fr-rge-contractors) | ADEME RGE Registry (156k+ certified energy contractors) | `$3.001` |
| 9 | [`fr-dvf-bdnb-property-intel`](https://apify.com/govdata-api/fr-dvf-bdnb-property-intel) | DGFiP DVF Tabular + CSTB BDNB (~32M buildings) | `$3.001` |
| 10 | [`fr-qualiopi-training-leads`](https://apify.com/govdata-api/fr-qualiopi-training-leads) | Ministry of Labor DGEFP (156k+ training organizations) | `$3.001` |

**Quick Connect via Hosted Remote MCP (`Streamable HTTP`):**
```json
{
  "mcpServers": {
    "govdata-api": {
      "url": "https://govdata-api.com/mcp"
    }
  }
}
```
Starter kit, n8n blueprints, Python & cURL examples → **[`Mastersam04/govdata-api-starter`](https://github.com/Mastersam04/govdata-api-starter)**

---

### [Dirigeant Serein](https://dirigeant-serein.fr) — French Founder Privacy & 2026 Compliance Hub
Free browser-side diagnostics directly querying official French state APIs (zero tracking, zero storage):
- **Pappers / INSEE / RGPD Address Exposure Diagnostic** + Decree n° 2025-840 & n° 2026-340 guides
- **2026–2027 E-Invoicing (PA / ex-PDP) Simulator** by SIREN
- **Commercial Domiciliation & Headquarters Transfer Comparator**

---

### Stack & Contact
- **Core Stack:** TypeScript · Node.js · Python · Cloudflare Workers / Pages / D1 / R2 / KV · Model Context Protocol (MCP) · n8n · Apify · Remotion
- **API & B2B Support:** [support@govdata-api.com](mailto:support@govdata-api.com) · [contact@dirigeant-serein.fr](mailto:contact@dirigeant-serein.fr)
- **Websites:** [govdata-api.com](https://govdata-api.com) · [dirigeant-serein.fr](https://dirigeant-serein.fr) · [samuelgodran.com](https://samuelgodran.com)
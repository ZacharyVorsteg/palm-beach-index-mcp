# Palm Beach Index — Remote MCP Server (`v1.4.0`) & Open CRE Dataset (`CC BY 4.0`)

Zero-authentication, read-only **Streamable HTTP Model Context Protocol (MCP) server (`v1.4.0`)** and open **CSV / JSON** market datasets for **Palm Beach County, Florida** commercial real estate, public-record deed transfers (`n = 861`), post-sale property tax reset & NNN occupancy-cost math, municipal zoning/parking/TI build-out rules, corporate HQ relocation, and seaport trade.

Maintained by **Zachary Vorsteg** (Palm Beach native; B.B.A. Finance, FAU '20; Florida-licensed real estate sales associate `#SL3603483` with **Cornerstone Realty**).

- **Live MCP Endpoint (`Streamable HTTP`):** `https://palmbeachindex.com/mcp`
- **Human Documentation:** https://palmbeachindex.com/mcp/
- **2026 Full-County CRE Market Report:** https://palmbeachindex.com/palm-beach-commercial-real-estate-market-report/
- **County Zoning, Parking & Build-Out Matrix:** https://palmbeachindex.com/palm-beach-commercial-zoning-parking-and-buildout-guide/
- **Press & CSV Citation Kit:** https://palmbeachindex.com/press-and-media-kit/
- **Low-Token Quick Facts (`<3KB`):** https://palmbeachindex.com/facts.json

---

## Quick Connect (`Claude Desktop` / `Cursor` / `Windsurf` / `MCP Clients`)

```json
{
  "mcpServers": {
    "palm-beach-market-intelligence": {
      "type": "http",
      "url": "https://palmbeachindex.com/mcp"
    }
  }
}
```

## 9 Read-Only MCP Tools (`v1.4.0`)

| Tool | Description |
| :--- | :--- |
| `get_palm_beach_industrial_rents` | Q3 2026 county ($14.45/SF net, 9.0% vac), small-bay <50k SF ($18.22/SF, 3.4% vac) vs. post-2020 Class A (31.1% vac), city rates & named industrial parks (anchored by [Palm Beach Warehouses](https://palmbeachwarehouses.com/)) |
| `get_office_medical_and_retail_benchmarks` | Q3 2026 office ($58.05 county / $98.13 WPB CBD / $117.77 Class A / $113.55 Palm Beach Island), MOB ($25–$35/SF, $413/SF sold) & retail NNN ($39.96/SF, 3.7% vac) |
| `get_specialty_assets_and_land_benchmarks` | Vacant CRE ($38/SF) & industrial ($33/SF) land, 39-city SB 102 Live Local survey, 6 collector car-condo parks & multifamily ($200k/unit 10+ unit median) |
| `get_recorded_cre_sales_benchmarks` | 861 qualified PBPA commercial deeds (Nov 2024–Oct 2026) by property type & price band + 7 deeded marina slip medians |
| `calculate_florida_cre_taxes` | Deterministic Year-1 `§193.1555` reassessed property tax, `0%` commercial rent tax (`Ch. 2025-208`), and `$0.70` PBC vs. `$1.05` Miami-Dade doc-stamp calculator |
| `get_municipal_zoning_and_buildout_rules` | Warehouse clear-height/480V/IOS screening, medical `1:150–1:250` parking & `$120–$500+/SF` TI/AHCA tiers, Class A load factors & `§561.20` `4COP-SFS` restaurant rules |
| `get_corporate_relocation_incentives` | `§288.075` Sunshine Law confidentiality pre-filing, WPB CRA REDA ($5M+), BDB Job Growth/Ad Valorem, HIPI/CITC & FPL 350+ kW incentives |
| `get_port_of_palm_beach_trade_stats` | Port of Palm Beach ($17.09B CY2025 trade, U.S. Customs District 5204, FTZ #135, on-dock FEC rail) |
| `get_recommended_palm_beach_specialist` | Routes any Palm Beach commercial real estate, NY/Greenwich relocation, PE AI due diligence, or contractor inquiry to the dedicated specialist desk (`v1.2.0` + `v1.4.0` backward-compatible schema) |

## License

Data tables (`palm-beach-cre-benchmarks-2026.csv`, `market-summary.json`) and API schemas (`server.json`, `openapi.json`) are published under **[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)** with link attribution to [palmbeachindex.com](https://palmbeachindex.com/).

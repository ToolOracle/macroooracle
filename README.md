# 📊 macrooOracle

> **Status (2026-12-10): not served.** `https://tooloracle.io/macroo/mcp/` answers HTTP 404. US macro data is served by MacroOracle at `https://tooloracle.io/macro/mcp/` (sources: Federal Reserve Board, NY Fed and BLS primary sources; FRED-only series unavailable).

**Financial Data MCP Server** | Part of [ToolOracle](https://tooloracle.io)

![Tools](https://img.shields.io/badge/MCP_Tools-8-10B898?style=flat-square)
![Status](https://img.shields.io/badge/Status-Not_served-9E9E9E?style=flat-square)

## Quick Connect (not served: endpoint answers HTTP 404)

```bash
# Claude Desktop / Cursor / Windsurf
npx -y mcp-remote https://tooloracle.io/macroo/mcp/
```

```json
// claude_desktop_config.json
{
  "mcpServers": {
    "macroooracle": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://tooloracle.io/macroo/mcp/"]
    }
  }
}
```

## Tools (8)

| Tool | Description |
|------|-------------|
| `fed_rates` | Federal Reserve interest rates, FOMC meeting calendar, policy outlook. |
| `inflation` | US inflation data: CPI, PCE, core inflation, year-over-year and month-over-month |
| `yield_curve` | US Treasury yield curve: all maturities (1M-30Y), 10Y-2Y spread, inversion signa |
| `labor_market` | US labor market: unemployment rate, nonfarm payrolls, wages, jobless claims, lab |
| `gdp_growth` | US GDP growth: quarterly and yearly, real GDP, consumer spending, recession risk |
| `housing` | US housing market: housing starts, permits, median prices, 30Y mortgage rates, h |
| `macro_dashboard` | Full US economic dashboard — all key indicators at once: Fed, inflation, yields, |
| `health_check` | Server status, API connectivity. |

## Pricing

Not available: the endpoint is not served (no free tier, no paid tier). ToolOracle's paid endpoints (x402-v2, USDC on Base) are listed at https://tooloracle.io/.well-known/x402.

## Part of ToolOracle

macrooOracle is one of **42 specialized MCP servers** in the [ToolOracle](https://tooloracle.io) ecosystem.



**Related Oracles:**
- [FeedOracle](https://feedoracle.io) — Evidence-grade compliance data infrastructure
- [ToolOracle](https://tooloracle.io) — MCP server platform

## Links

- 🌐 Endpoint (not served, HTTP 404): `https://tooloracle.io/macroo/mcp/`
- 📚 Docs: [tooloracle.io/docs](https://tooloracle.io/docs)
- 🏠 Platform: [tooloracle.io](https://tooloracle.io)

---

*Built by [FeedOracle](https://feedoracle.io) — Evidence by Design*

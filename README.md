# Financial Sales Insider MCP Server

Connect Claude, ChatGPT, Cursor or any MCP client to the public, read-only Financial Sales Insider Model Context Protocol server.

Financial Sales Insider is a tax marketplace that helps people find tax businesses. This remote MCP server lets AI assistants search FSI tax guides, read sourced IRS and FBI research datasets, run 2026 and 2027 tax calculator estimates, check 2026 S corporation state rules, and look up published tax firm profiles.

- Remote MCP endpoint: `https://www.financialsalesinsider.com/mcp`
- Documentation and setup guide: https://www.financialsalesinsider.com/mcp-server
- OpenAPI specification (public read API): https://www.financialsalesinsider.com/api/v1/openapi.json
- Transport: Streamable HTTP (POST JSON-RPC 2.0, stateless, returns JSON)
- Protocol versions: `2025-11-25`, `2025-06-18`, `2025-03-26`
- Authentication: None required (public read-only, 30 requests per minute per IP)

All responses are general tax information, not tax advice.

## Quick start

### Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "financial-sales-insider": {
      "url": "https://www.financialsalesinsider.com/mcp"
    }
  }
}
```

### Claude Desktop (via `mcp-remote`)

```json
{
  "mcpServers": {
    "financial-sales-insider": {
      "command": "npx",
      "args": ["mcp-remote", "https://www.financialsalesinsider.com/mcp"]
    }
  }
}
```

### ChatGPT / custom remote connectors

- Server URL: `https://www.financialsalesinsider.com/mcp`
- Authentication: None

## Tools (11, all read-only)

| Tool | What it does |
| --- | --- |
| `search_tax_guides` | Search FSI personal and business tax guides, state tax help pages, research studies and calculators by keyword, state and section. |
| `get_tax_guide` | Read the Markdown twin (`index.md`) of any indexed FSI page. |
| `list_research_datasets` | List FSI's four published research datasets with source names, periods covered and CSV URLs. |
| `get_research_data` | Query rows from FSI's sourced IRS, FBI IC3 and Census research CSVs with optional filtering. |
| `estimate_irs_penalty_and_interest` | Estimate IRS late-filing and late-payment penalties and interest for an ordinary 2025 federal individual return. |
| `estimate_capital_gains_tax` | Estimate federal capital gains tax and net investment income tax for one ordinary investment sale in 2026 or 2027. |
| `plan_quarterly_estimated_tax` | Plan 2026 or 2027 federal quarterly estimated tax payments, applying withholding and prior-year safe-harbor rules. |
| `get_s_corp_state_rules` | Check 2026 S corporation vs. LLC official state references and review coverage across all 50 states and DC. |
| `list_tax_services` | List FSI's 11 tax service categories and published state firm counts. |
| `search_firms` | Search published, consented public tax firm listings by state, ZIP or service slug. |
| `get_firm` | Read one published public tax firm profile by slug. |

## Example prompts

- "Search Financial Sales Insider for guides on choosing a CPA vs enrolled agent and read the top match."
- "Use Financial Sales Insider to pull IRS Data Book FY 2025 Social Security levy statistics and show the source column."
- "Estimate 2025 IRS late-filing and late-payment penalties on $12,000 of unpaid tax filed on 2026-06-15 and paid on 2026-09-01."
- "Estimate 2026 federal capital gains tax for a single filer with $110,000 ordinary taxable income selling long-term stock for $80,000 with a $30,000 basis."

## Privacy and limits

- Public and read-only. No account, API key or personal data is required.
- Do not send Social Security numbers, taxpayer names, account numbers or private tax records in tool arguments.
- Anonymous rate limit: 30 requests per minute per IP (shared with the public read API).

## Publisher

Published by Financial Sales Insider (John Logan, CEO).
Website: https://www.financialsalesinsider.com
License: MIT

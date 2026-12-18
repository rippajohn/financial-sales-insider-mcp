# Financial Sales Insider Tax Help

## Tagline
US tax guides, sourced IRS statistics and 2026-2027 IRS penalty, capital gains and estimated tax tools.

## Description
Financial Sales Insider is a tax marketplace that helps people find tax businesses. This free, public, read-only remote MCP server connects Claude, ChatGPT, Cursor and other MCP clients to FSI tax guides by state, sourced IRS, FBI IC3 and Census research datasets, 2026 S corporation state rules, and tested 2026-2027 calculators for IRS penalties and interest, federal capital gains tax and quarterly estimated tax. It uses Streamable HTTP at https://www.financialsalesinsider.com/mcp and needs no account, API key or sign-in. General tax information, not tax advice.

## Setup Requirements
None. No API keys or environment variables are needed. Add the remote URL https://www.financialsalesinsider.com/mcp to your MCP client.

## Category
Finance

## Features
- Search and read Financial Sales Insider tax guides by topic and state
- Read sourced IRS, FBI IC3 and Census research datasets
- Estimate 2025 IRS failure-to-file and failure-to-pay penalties and interest
- Estimate 2026 or 2027 federal capital gains tax
- Plan 2026 or 2027 quarterly estimated tax payments
- Check 2026 S corporation rules by state
- List tax service categories and search published public tax firm listings
- Read-only: every tool only reads data

## Getting Started
- "How much IRS penalty and interest would I owe on a $12,000 balance filed 5 months late?"
- "Estimate my 2026 federal capital gains tax on a $40,000 long-term gain with $90,000 of income, filing single."
- "Which states tax S corporations at the entity level in 2026?"
- Tool: search_tax_guides: find FSI tax guides on a topic
- Tool: get_tax_guide: read one guide
- Tool: list_research_datasets: list sourced research datasets
- Tool: get_research_data: read one dataset
- Tool: estimate_irs_penalty_and_interest: estimate IRS penalties and interest
- Tool: estimate_capital_gains_tax: estimate federal capital gains tax
- Tool: plan_quarterly_estimated_tax: plan quarterly estimated tax payments
- Tool: get_s_corp_state_rules: read 2026 S corporation rules for a state
- Tool: list_tax_services: list tax service categories
- Tool: search_firms: search published tax firm listings
- Tool: get_firm: read one published firm listing

## Tags
tax, irs, cpa, enrolled agent, finance, tax calculator, capital gains, estimated tax, irs penalty, s corporation, research, remote, read-only

## Documentation URL
https://www.financialsalesinsider.com/mcp-server

## Health Check URL
https://www.financialsalesinsider.com/mcp

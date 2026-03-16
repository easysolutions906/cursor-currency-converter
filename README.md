# Currency Converter

Currency conversion plugin for Cursor. Built for developers working on e-commerce, fintech, or international applications that handle multiple currencies.

## What It Does

Convert between 30+ currencies with real-time exchange rates and look up historical rates for any date. Get accurate conversion results and rate metadata without leaving your editor.

## Tools

| Tool | Description |
|------|-------------|
| `currency_convert` | Convert an amount between two currencies with current rates |
| `currency_historical` | Look up exchange rates for a specific historical date |

## Skills

- **convert-currency** — Convert between currencies with rate and date information
- **historical-rates** — Look up past exchange rates for financial reporting and reconciliation

## Rules

- **currency-best-practices** — Enforces safe currency handling: integer math for money, ISO 4217 codes, rate caching, and audit-friendly storage patterns

## Installation

1. Copy or clone this directory into your Cursor workspace
2. Cursor will detect the `.cursor-plugin/plugin.json` manifest and `.mcp.json` config automatically
3. The MCP server (`@easysolutions906/mcp-finance`) will be installed on first use via `npx`

## Author

easysolutions906

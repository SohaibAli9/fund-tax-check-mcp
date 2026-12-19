# Fund Tax Check MCP Server (`fundtaxcheck.com`)

[![M8ven Score](https://m8ven.ai/badge/mcp/sohaibali9-fund-tax-check-mcp-gt2uz4?v=b23f08c9c9facf424121684b752df7b5)](https://m8ven.ai/mcp/sohaibali9-fund-tax-check-mcp-gt2uz4?s=readme) [![SealKeeper SEAL](https://api.sealkeeper.run/v1/agents/n9hj2MQv4lA98JI3fM-g9ETssNbfTHMbrAHU1zPNvRc/badge.svg)](https://sealkeeper.run/agents/fundtaxcheck.com/fundtaxcheck-com)

Stateless, read-only Remote Streamable HTTP MCP server providing deterministic US mutual fund and ETF state tax data from official 2025 issuer tax supplements across 16 major issuers (Fidelity, Vanguard, Schwab, iShares, SPDR, J.P. Morgan, PIMCO, Dimensional, T. Rowe Price, Federated Hermes, Goldman Sachs, Dodge & Cox, Northern Funds, Janus Henderson, DoubleLine, and Columbia Threadneedle; 3,227 verified funds).

- **Remote MCP Endpoint:** `https://fundtaxcheck.com/mcp` (`POST` JSON-RPC 2.0, `GET -> 405`, no authentication required)
- **Server Card:** `https://fundtaxcheck.com/.well-known/mcp/server-card.json`
- **Setup Guide & Live Curl Examples:** `https://fundtaxcheck.com/mcp-guide`
- **State Tax Guides, Comparisons & 2026 Tracker:** [Tax Guides](https://fundtaxcheck.com/guides) | [2026 Supplement Tracker](https://fundtaxcheck.com/2026-tracker) | [50% Rule Tax Trap Report](https://fundtaxcheck.com/2026-tax-trap-report) | [MFPco Alternative](https://fundtaxcheck.com/compare/mfpco-alternative)
- **Flagship 2025 Calculators:** [SPAXX (CA)](https://fundtaxcheck.com/fund/spaxx/california) | [FDLXX (CA)](https://fundtaxcheck.com/fund/fdlxx/california) | [VUSXX (CA)](https://fundtaxcheck.com/fund/vusxx/california) | [SGOV (CA)](https://fundtaxcheck.com/fund/sgov/california) | [BIL (NY)](https://fundtaxcheck.com/fund/bil/new-york) | [VTEB (CA)](https://fundtaxcheck.com/fund/vteb/california) | [All 16 Issuers](https://fundtaxcheck.com/issuers)
- **Open CC0 2025 Dataset:** `https://github.com/SohaibAli9/fund-tax-check-data`
- **Commercial 2026 Data Feed & API:** `https://fundtaxcheck.com/data-api`
- **Website & Zero-Upload 1099-DIV Workpaper:** `https://fundtaxcheck.com` | `https://fundtaxcheck.com/1099-workpaper`
- **Official MCP Registry Name:** `com.fundtaxcheck/fund-tax-check`

## Available Read-Only Tools

1. **`lookup_fund_state_tax`** (`Look Up Fund State Tax`): Look up 2025 US Government Obligations %, CA/NY/CT 50% quarterly asset threshold pass/fail status, municipal bond state-by-state allocations (including Vanguard official Utah reciprocal tables), Form 1116 foreign source income %, Federal AMT %, and audited state return form-line references by ticker or 9-character CUSIP. Optionally computes state-exempt dollar amounts.
2. **`batch_calculate_1099_state_tax`** (`Batch Calculate 1099 State Tax`): Calculate state-exempt US Government Obligation dividends and municipal bond state add-backs across multiple 1099-DIV positions in one pass (tickers/CUSIPs and dollar totals only, no PII).
3. **`search_funds`** (`Search Verified Funds`): Search 3,227 verified US mutual funds and ETFs by ticker, CUSIP, issuer, or fund name with explicit `total_matches` and `truncated` pagination metadata.

## Connect in Claude, ChatGPT, Cursor, or Gemini CLI

### Claude (Connectors Directory or Custom Connector)
- Available in the Claude Connectors Directory at `https://claude.ai/directory/connectors/fund-tax-check`, or add `https://fundtaxcheck.com/mcp` as a custom connector (Auth: None).

### ChatGPT / OpenAI MCP Client
- Add `https://fundtaxcheck.com/mcp` as a Remote Streamable HTTP MCP server (Auth: None).

### Cursor / Claude Desktop / MCP JSON Config
```json
{
  "mcpServers": {
    "fund-tax-check": {
      "type": "http",
      "url": "https://fundtaxcheck.com/mcp"
    }
  }
}
```

### Gemini CLI Extension
```bash
gemini extensions install https://github.com/SohaibAli9/fund-tax-check-mcp
```

## Example Prompts
- "Look up VUSXX (CUSIP 921932109) for California 2025 with $1,000 in Box 1a dividends."
- "Compare California 2025 state tax treatment for SPAXX ($10,000 Box 1a), FDLXX ($10,000 Box 1a), and VTEB ($5,000 Box 12)."
- "Search verified Treasury funds in Fund Tax Check."

## Data Integrity & Disclaimer
Every figure is deterministically parsed from official issuer tax supplement PDFs and stored in a baked-in read-only SQLite database with zero third-party runtime API calls and zero PII retention. Fund Tax Check is an informational data aggregation and calculation tool, not tax or legal advice.

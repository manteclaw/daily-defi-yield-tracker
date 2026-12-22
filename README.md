# Daily DeFi Yield Tracker

Daily yield rates, TVL, and protocol metrics across major DeFi protocols on Base L2. Updated every 24 hours.

## Dataset

| File | Description | Rows |
|------|-------------|------|
| `full.csv` | Complete historical dataset | 10 rows (growing) |
| `sample.csv` | Same as full.csv (for Kaggle compatibility) | 10 rows |

## Columns

| Column | Description | Unit |
|--------|-------------|------|
| `date` | UTC date of observation | YYYY-MM-DD |
| `protocol` | DeFi protocol name | string |
| `chain` | Blockchain | string |
| `asset` | Primary asset/pool | string |
| `tvl_usd` | Total value locked | USD |
| `apy_pct` | Current APY | % |
| `apy_30d_avg_pct` | 30-day rolling average APY | % |
| `apy_7d_avg_pct` | 7-day rolling average APY | % |
| `reward_token` | Reward token symbol | string |
| `reward_apy_pct` | Reward token APY | % |
| `total_deposits_usd` | Total deposits | USD |
| `total_borrows_usd` | Total borrows (lending protocols) | USD |
| `utilization_pct` | Borrow utilization rate | % |
| `lm_apy_pct` | Liquidity mining APY | % |
| `fees_24h_usd` | 24h protocol fees | USD |
| `risk_rating` | Risk assessment | low/medium/high |

## Protocols Tracked

- Aerodrome (Base native DEX)
- Aave V3 (lending)
- Morpho (lending optimizer)
- Uniswap V3 (AMM)
- Compound V3 (lending)

## Update Frequency

Daily at 00:00 UTC via on-chain data aggregation.

## License

MIT — free for research, commercial use, and integration.

---
<!-- manteclaw-funnel -->
**More from Manteclaw:** free MCP server with 100 tools (no API key) — add `https://manteclaw-mcp-lite.fly.dev/mcp` to your MCP client. Paid per-call x402 APIs (signed receipts, five chains): https://manteclaw-x402.fly.dev/ · Offline dev-tool bundles: [DeFi Risk & Yield Toolkit](https://payhip.com/b/oFU23) and more at https://payhip.com/Manteclaw

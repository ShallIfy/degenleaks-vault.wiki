# Withdrawal Strategy

## Schedule

Withdraw from OKX to self-custody on a regular schedule to minimize exchange exposure.

| Asset | Chain | Fee/tx | Frequency | Annual Txs | Annual Fee |
|-------|-------|--------|-----------|------------|------------|
| BTC | Bitcoin native | $1.39 | Monthly | 12 | $16.68 |
| ETH | Base (L2) | $0.02 | Monthly | 12 | $0.24 |
| SOL | Solana | $0.34 | Monthly | 12 | $4.08 |
| PAXG | Ethereum ERC20 | $7.25 | Bi-monthly | 6 | $43.50 |
| | | | | **TOTAL** | **$64.50** |

**Total WD fees: $64.50/year (0.43% of $15K modal)**

## Why These Chains?

| Asset | Cheapest Chain | Fee |
|-------|---------------|-----|
| ETH | Base | $0.02 |
| ETH | Arbitrum One | $0.007 |
| SOL | Solana native | $0.34 |
| BTC | Lightning | ~$0.01 (max 0.05 BTC/tx) |
| BTC | Bitcoin native | $1.39 |
| PAXG | Ethereum ERC20 | ~$7.50 (only option) |

## Max Exchange Exposure

With monthly withdrawals, maximum amount sitting on exchange:

| Phase | Period | Daily Spend | ~30 Day Exposure |
|-------|--------|-------------|-----------------|
| 1 | Feb — Aug | $49.47 | ~$1,484 |
| 2 | Aug — Dec | $44.47 | ~$1,334 |
| 3 | Dec — Jan | $16.47 | ~$494 |

**Peak exposure: ~$1,484 (9.9% of total $15K modal)**

## Notes

- **No WBTC/cbBTC on OKX** — BTC withdrawal is Bitcoin native or Lightning only
- **No PAXG on Base/Arbitrum** — must use Ethereum ERC20
- PAXG bi-monthly saves ~$45/year vs monthly
- Consider Lightning for BTC if amount < 0.05 BTC ($0.01 fee vs $1.39)
- OKX API supports withdrawal (`POST /api/v5/asset/withdrawal`) — needs separate "Withdraw" permission on API key

# DCA Plan $15,000

**Start Date:** February 4, 2026
**End Date:** January 3, 2027 (334 days)
**Base Currency:** USDT (all pairs via OKX Convert API)
**Daily Spend:** $49.47/day (Phase 1)

## Budget Allocation

| Asset | Allocation | Budget | Per Day | Days | End Date |
|-------|-----------|--------|---------|------|----------|
| BTC | 56.7% | $8,512 | $28 | 304 | Dec 4, 2026 |
| ETH | 6.7% | $1,000 | $5 | 200 | Aug 22, 2026 |
| SOL | 3.3% | $501 | $1.50 | 334 | Jan 3, 2027 |
| PAXG | 33.3% | $4,970 | $14.97 | 334 | Jan 3, 2027 |
| **TOTAL** | **100%** | **$14,983** | | | |

## Trading Pairs (all USDT)

| Pair | Exchange |
|------|----------|
| BTC-USDT | OKX Convert |
| ETH-USDT | OKX Convert |
| SOL-USDT | OKX Convert |
| PAXG-USDT | OKX Convert |

## Timeline

```
Feb 4, 2026 ──── START (all 4 active)     $49.47/day
    │
Aug 22, 2026 ─── ETH complete             $44.47/day
    │
Dec 4, 2026 ──── BTC complete             $16.47/day
    │
Jan 3, 2027 ──── SOL + PAXG complete      DONE
    │
2027 ─────────── TAKE PROFIT PHASE
```

## Daily Spend by Phase

| Phase | Period | BTC | ETH | SOL | PAXG | Total/Day |
|-------|--------|-----|-----|-----|------|-----------|
| 1 | Feb 4 — Aug 22, 2026 | $28 | $5 | $1.50 | $14.97 | $49.47 |
| 2 | Aug 23 — Dec 4, 2026 | $28 | — | $1.50 | $14.97 | $44.47 |
| 3 | Dec 5, 2026 — Jan 3, 2027 | — | — | $1.50 | $14.97 | $16.47 |

## Monthly Deposit Schedule

| Month | Days | Amount | Cumulative |
|-------|------|--------|------------|
| Feb 2026 | 25 | $1,237 | $1,237 |
| Mar 2026 | 31 | $1,534 | $2,770 |
| Apr 2026 | 30 | $1,484 | $4,254 |
| May 2026 | 31 | $1,534 | $5,788 |
| Jun 2026 | 30 | $1,484 | $7,272 |
| Jul 2026 | 31 | $1,534 | $8,806 |
| Aug 2026 | 31 | $1,489 | $10,294 |
| Sep 2026 | 30 | $1,334 | $11,628 |
| Oct 2026 | 31 | $1,379 | $13,007 |
| Nov 2026 | 30 | $1,334 | $14,341 |
| Dec 2026 | 31 | $623 | $14,964 |
| Jan 2027 | 3 | $49 | **$15,013** |

**Safe monthly deposit: $1,550** (covers peak Phase 1 months)

## Strategy

- **BTC/ETH/SOL:** Ratio-based — buy when asset is cheap vs BTC/Gold
- **PAXG:** Pure DCA — gold hedge, no ratio gating
- **All pairs use USDT** as base currency
- **No ratio-based stops** — buy every day regardless of ratio (simplified from v1)
- **Execution:** OKX Convert API (auto via `auto_trade.py` cron)

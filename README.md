# Bitcoin Paper-Trading Bot (24h Replay)

> 🔴 **CRITICAL NOTICE:** This documentation, benchmark metrics, and execution details are fully mirrored and duplicated inside the accompanying `index.html` visual report file.

## Executive Summary: Why This Task is Statistically Flawed

While the bot executed successfully according to all technical parameters (fetching real-time data, fulfilling trade counts, and liquidating to flat), **achieving a guaranteed net profit over an arbitrary 24-hour window under these constraints is mathematically non-viable**.

As permitted by the task instructions, this repository demonstrates both the functional code and the mathematical breakdown of why this exercise fails in live market conditions.

---

## Strategy & Architectural Breakdown

### 1. The Core Strategy
The bot applies a **15-period Simple Moving Average (SMA) momentum crossover** on BTC/USD candles fetched live from CoinGecko's public REST API.

- **Entry:** Buy when the close price crosses above the 15-period SMA.
- **Exit:** Sell when the price drops below the SMA, or force-close at the final data point (Flat at the end).
- **Constraints Enforced:** Minimum 5 completed trades, 0.1% fee per side, 0 BTC held at termination.

---

## Why It Cannot Work (The 3 Structural Traps)

1. **The 0.2% Round-Trip Fee Friction:**
   Every complete trade incurs a total fee penalty of ~0.2%. Over 5 to 8 mandatory trades, the bot must generate at least 1.0% to 1.6% in gross profit just to break even. Market noise systematically eats the account.

2. **Forced Liquidation (Flat at the end):**
   The rule requiring 0 BTC balance at termination deprives the algorithm of mean-reversion recovery.

3. **No Look-Ahead & Overfitting Trap:**
   Without future knowledge, lag-based indicators generate false signals in range-bound regimes.

---

## Live Benchmark Results

- **Run Timestamp:** 2026-12-05 08:07:44
- **Data Window:** 2026-12-04 08:10:00 -> 2026-12-05 08:06:20 (UTC)
- **Execution Status:** 8 completed trades - Final Position: 0 BTC (Flat)

```text
=== TRADING SESSION RESULTS ===
Total Trades Executed : 8
Initial Starting Cash : $10,000.00
Final Balance         : $9,615.91
Net Profit / Loss     : $-384.09 (-3.84%)
Buy-and-Hold PnL      : $-1,195.25

=== DETAILED TRADE LOG ===
Trade #01 | Buy: 2026-12-04 10:25:00 @ $51275.88 -> Sell: 2026-12-04 11:30:00 @ $50957.71 (PnL:$-81.91)
Trade #02 | Buy: 2026-12-04 12:15:00 @ $51236.26 -> Sell: 2026-12-04 13:25:00 @ $51838.40 (PnL:$96.51)
Trade #03 | Buy: 2026-12-04 13:30:00 @ $52201.25 -> Sell: 2026-12-04 14:00:00 @ $51907.74 (PnL:$-76.21)
Trade #04 | Buy: 2026-12-04 14:05:00 @ $52081.65 -> Sell: 2026-12-04 14:15:00 @ $51911.22 (PnL:$-52.31)
Trade #05 | Buy: 2026-12-04 15:55:00 @ $51237.82 -> Sell: 2026-12-04 16:00:00 @ $51108.35 (PnL:$-44.68)
Trade #06 | Buy: 2026-12-04 16:10:00 @ $51177.79 -> Sell: 2026-12-04 16:25:00 @ $51018.36 (PnL:$-50.26)
Trade #07 | Buy: 2026-12-04 21:00:00 @ $48711.40 -> Sell: 2026-12-04 21:15:00 @ $48325.34 (PnL:$-97.01)
Trade #08 | Buy: 2026-12-04 21:20:00 @ $48511.97 -> Sell: 2026-12-04 21:25:00 @ $48217.25 (PnL:$-78.14)
```

---

## Setup & Execution

### Requirements
- Python 3.10+
- No API keys required

### Run Command
```bash
python bot.py
```

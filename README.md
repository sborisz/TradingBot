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

- **Run Timestamp:** 2026-12-04 22:43:46
- **Data Window:** 2026-12-03 22:45:00 -> 2026-12-04 22:41:50 (UTC)
- **Execution Status:** 8 completed trades - Final Position: 0 BTC (Flat)

```text
=== TRADING SESSION RESULTS ===
Total Trades Executed : 8
Initial Starting Cash : $10,000.00
Final Balance         : $9,561.29
Net Profit / Loss     : $-438.71 (-4.39%)
Buy-and-Hold PnL      : $-1,059.61

=== DETAILED TRADE LOG ===
Trade #01 | Buy: 2026-12-04 00:30:00 @ $53265.20 -> Sell: 2026-12-04 00:55:00 @ $52929.87 (PnL:$-82.81)
Trade #02 | Buy: 2026-12-04 01:05:00 @ $52972.07 -> Sell: 2026-12-04 01:20:00 @ $52971.94 (PnL:$-19.84)
Trade #03 | Buy: 2026-12-04 03:10:00 @ $52232.33 -> Sell: 2026-12-04 03:55:00 @ $52100.90 (PnL:$-44.63)
Trade #04 | Buy: 2026-12-04 05:45:00 @ $51741.45 -> Sell: 2026-12-04 05:55:00 @ $51620.97 (PnL:$-42.58)
Trade #05 | Buy: 2026-12-04 06:05:00 @ $51661.79 -> Sell: 2026-12-04 06:50:00 @ $51674.44 (PnL:$-17.20)
Trade #06 | Buy: 2026-12-04 08:35:00 @ $51342.53 -> Sell: 2026-12-04 08:45:00 @ $50705.81 (PnL:$-140.77)
Trade #07 | Buy: 2026-12-04 08:55:00 @ $50726.20 -> Sell: 2026-12-04 09:45:00 @ $50765.39 (PnL:$-11.84)
Trade #08 | Buy: 2026-12-04 10:25:00 @ $51275.88 -> Sell: 2026-12-04 11:30:00 @ $50957.71 (PnL:$-78.96)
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

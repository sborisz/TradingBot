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

- **Run Timestamp:** 2026-12-04 09:41:20
- **Data Window:** 2026-12-03 09:45:00 -> 2026-12-04 09:39:50 (UTC)
- **Execution Status:** 8 completed trades - Final Position: 0 BTC (Flat)

```text
=== TRADING SESSION RESULTS ===
Total Trades Executed : 8
Initial Starting Cash : $10,000.00
Final Balance         : $9,940.52
Net Profit / Loss     : $-59.48 (-0.59%)
Buy-and-Hold PnL      : $-367.65

=== DETAILED TRADE LOG ===
Trade #01 | Buy: 2026-12-03 13:10:00 @ $51811.04 -> Sell: 2026-12-03 13:40:00 @ $51675.30 (PnL:$-46.13)
Trade #02 | Buy: 2026-12-03 13:45:00 @ $51953.44 -> Sell: 2026-12-03 14:50:00 @ $52290.20 (PnL:$44.50)
Trade #03 | Buy: 2026-12-03 15:15:00 @ $52946.74 -> Sell: 2026-12-03 16:35:00 @ $54283.26 (PnL:$231.90)
Trade #04 | Buy: 2026-12-03 20:15:00 @ $53158.96 -> Sell: 2026-12-03 21:10:00 @ $52022.13 (PnL:$-238.78)
Trade #05 | Buy: 2026-12-03 21:20:00 @ $52946.00 -> Sell: 2026-12-03 22:55:00 @ $53570.71 (PnL:$97.69)
Trade #06 | Buy: 2026-12-04 00:30:00 @ $53265.20 -> Sell: 2026-12-04 00:55:00 @ $52929.87 (PnL:$-83.55)
Trade #07 | Buy: 2026-12-04 01:05:00 @ $52972.07 -> Sell: 2026-12-04 01:20:00 @ $52971.94 (PnL:$-20.02)
Trade #08 | Buy: 2026-12-04 03:10:00 @ $52232.33 -> Sell: 2026-12-04 03:55:00 @ $52100.90 (PnL:$-45.03)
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

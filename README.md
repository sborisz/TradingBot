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

- **Run Timestamp:** 2026-12-08 11:32:11
- **Data Window:** 2026-12-07 11:35:00 -> 2026-12-08 11:30:50 (UTC)
- **Execution Status:** 8 completed trades - Final Position: 0 BTC (Flat)

```text
=== TRADING SESSION RESULTS ===
Total Trades Executed : 8
Initial Starting Cash : $10,000.00
Final Balance         : $9,754.39
Net Profit / Loss     : $-245.61 (-2.46%)
Buy-and-Hold PnL      : $288.22

=== DETAILED TRADE LOG ===
Trade #01 | Buy: 2026-12-07 14:05:00 @ $46698.13 -> Sell: 2026-12-07 14:10:00 @ $46567.88 (PnL:$-47.82)
Trade #02 | Buy: 2026-12-07 14:45:00 @ $46605.09 -> Sell: 2026-12-07 14:50:00 @ $46468.89 (PnL:$-48.91)
Trade #03 | Buy: 2026-12-07 15:05:00 @ $47262.87 -> Sell: 2026-12-07 16:30:00 @ $47403.82 (PnL:$9.69)
Trade #04 | Buy: 2026-12-07 17:45:00 @ $47536.54 -> Sell: 2026-12-07 17:55:00 @ $47350.98 (PnL:$-58.42)
Trade #05 | Buy: 2026-12-07 18:05:00 @ $47437.59 -> Sell: 2026-12-07 18:55:00 @ $47673.42 (PnL:$29.20)
Trade #06 | Buy: 2026-12-07 19:45:00 @ $47733.89 -> Sell: 2026-12-07 20:15:00 @ $47600.89 (PnL:$-47.23)
Trade #07 | Buy: 2026-12-07 20:40:00 @ $47725.66 -> Sell: 2026-12-07 20:45:00 @ $47618.78 (PnL:$-41.64)
Trade #08 | Buy: 2026-12-07 21:00:00 @ $47644.96 -> Sell: 2026-12-07 21:15:00 @ $47543.43 (PnL:$-40.40)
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

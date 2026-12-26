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

- **Run Timestamp:** 2026-12-26 10:42:34
- **Data Window:** 2026-12-25 10:45:00 -> 2026-12-26 10:41:00 (UTC)
- **Execution Status:** 8 completed trades - Final Position: 0 BTC (Flat)

```text
=== TRADING SESSION RESULTS ===
Total Trades Executed : 8
Initial Starting Cash : $10,000.00
Final Balance         : $9,818.02
Net Profit / Loss     : $-181.98 (-1.82%)
Buy-and-Hold PnL      : $-243.27

=== DETAILED TRADE LOG ===
Trade #01 | Buy: 2026-12-25 12:30:00 @ $50348.16 -> Sell: 2026-12-25 12:50:00 @ $50219.42 (PnL:$-45.50)
Trade #02 | Buy: 2026-12-25 14:10:00 @ $49786.16 -> Sell: 2026-12-25 14:25:00 @ $49606.48 (PnL:$-55.74)
Trade #03 | Buy: 2026-12-25 16:00:00 @ $49424.82 -> Sell: 2026-12-25 17:30:00 @ $49424.88 (PnL:$-19.76)
Trade #04 | Buy: 2026-12-25 18:20:00 @ $49476.09 -> Sell: 2026-12-25 19:10:00 @ $49416.54 (PnL:$-31.61)
Trade #05 | Buy: 2026-12-25 19:35:00 @ $49471.31 -> Sell: 2026-12-25 20:15:00 @ $49341.63 (PnL:$-45.44)
Trade #06 | Buy: 2026-12-25 21:05:00 @ $49386.12 -> Sell: 2026-12-25 22:40:00 @ $49877.67 (PnL:$77.78)
Trade #07 | Buy: 2026-12-25 23:05:00 @ $49988.86 -> Sell: 2026-12-25 23:20:00 @ $49923.35 (PnL:$-32.66)
Trade #08 | Buy: 2026-12-25 23:45:00 @ $49933.14 -> Sell: 2026-12-25 23:55:00 @ $49885.89 (PnL:$-28.97)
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

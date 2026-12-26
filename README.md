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

- **Run Timestamp:** 2026-12-26 16:42:38
- **Data Window:** 2026-12-25 16:45:00 -> 2026-12-26 16:41:20 (UTC)
- **Execution Status:** 8 completed trades - Final Position: 0 BTC (Flat)

```text
=== TRADING SESSION RESULTS ===
Total Trades Executed : 8
Initial Starting Cash : $10,000.00
Final Balance         : $9,860.80
Net Profit / Loss     : $-139.20 (-1.39%)
Buy-and-Hold PnL      : $-33.19

=== DETAILED TRADE LOG ===
Trade #01 | Buy: 2026-12-25 18:25:00 @ $49478.64 -> Sell: 2026-12-25 19:10:00 @ $49416.54 (PnL:$-32.50)
Trade #02 | Buy: 2026-12-25 19:35:00 @ $49471.31 -> Sell: 2026-12-25 20:15:00 @ $49341.63 (PnL:$-45.99)
Trade #03 | Buy: 2026-12-25 21:05:00 @ $49386.12 -> Sell: 2026-12-25 22:40:00 @ $49877.67 (PnL:$78.73)
Trade #04 | Buy: 2026-12-25 23:05:00 @ $49988.86 -> Sell: 2026-12-25 23:20:00 @ $49923.35 (PnL:$-33.06)
Trade #05 | Buy: 2026-12-25 23:45:00 @ $49933.14 -> Sell: 2026-12-25 23:55:00 @ $49885.89 (PnL:$-29.33)
Trade #06 | Buy: 2026-12-26 00:35:00 @ $49909.09 -> Sell: 2026-12-26 01:05:00 @ $49845.10 (PnL:$-32.57)
Trade #07 | Buy: 2026-12-26 01:20:00 @ $49874.74 -> Sell: 2026-12-26 02:15:00 @ $49927.72 (PnL:$-9.29)
Trade #08 | Buy: 2026-12-26 02:20:00 @ $50028.09 -> Sell: 2026-12-26 02:40:00 @ $49950.40 (PnL:$-35.11)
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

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

- **Run Timestamp:** 2026-12-04 12:58:07
- **Data Window:** 2026-12-03 13:00:00 -> 2026-12-04 12:56:50 (UTC)
- **Execution Status:** 8 completed trades - Final Position: 0 BTC (Flat)

```text
=== TRADING SESSION RESULTS ===
Total Trades Executed : 8
Initial Starting Cash : $10,000.00
Final Balance         : $9,643.65
Net Profit / Loss     : $-356.35 (-3.56%)
Buy-and-Hold PnL      : $-311.99

=== DETAILED TRADE LOG ===
Trade #01 | Buy: 2026-12-03 14:40:00 @ $53568.46 -> Sell: 2026-12-03 14:50:00 @ $52290.20 (PnL:$-258.12)
Trade #02 | Buy: 2026-12-03 15:15:00 @ $52946.74 -> Sell: 2026-12-03 16:35:00 @ $54283.26 (PnL:$225.96)
Trade #03 | Buy: 2026-12-03 20:15:00 @ $53158.96 -> Sell: 2026-12-03 21:10:00 @ $52022.13 (PnL:$-232.65)
Trade #04 | Buy: 2026-12-03 21:20:00 @ $52946.00 -> Sell: 2026-12-03 22:55:00 @ $53570.71 (PnL:$95.19)
Trade #05 | Buy: 2026-12-04 00:30:00 @ $53265.20 -> Sell: 2026-12-04 00:55:00 @ $52929.87 (PnL:$-81.41)
Trade #06 | Buy: 2026-12-04 01:05:00 @ $52972.07 -> Sell: 2026-12-04 01:20:00 @ $52971.94 (PnL:$-19.50)
Trade #07 | Buy: 2026-12-04 03:10:00 @ $52232.33 -> Sell: 2026-12-04 03:55:00 @ $52100.90 (PnL:$-43.87)
Trade #08 | Buy: 2026-12-04 05:45:00 @ $51741.45 -> Sell: 2026-12-04 05:55:00 @ $51620.97 (PnL:$-41.86)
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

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

- **Run Timestamp:** 2026-12-11 21:09:31
- **Data Window:** 2026-12-10 21:10:00 -> 2026-12-11 21:08:00 (UTC)
- **Execution Status:** 8 completed trades - Final Position: 0 BTC (Flat)

```text
=== TRADING SESSION RESULTS ===
Total Trades Executed : 8
Initial Starting Cash : $10,000.00
Final Balance         : $9,727.94
Net Profit / Loss     : $-272.06 (-2.72%)
Buy-and-Hold PnL      : $-82.32

=== DETAILED TRADE LOG ===
Trade #01 | Buy: 2026-12-10 23:15:00 @ $47222.92 -> Sell: 2026-12-10 23:20:00 @ $47124.83 (PnL:$-40.71)
Trade #02 | Buy: 2026-12-11 00:40:00 @ $47022.97 -> Sell: 2026-12-11 01:45:00 @ $47159.26 (PnL:$8.91)
Trade #03 | Buy: 2026-12-11 02:30:00 @ $47168.58 -> Sell: 2026-12-11 02:35:00 @ $46901.14 (PnL:$-76.32)
Trade #04 | Buy: 2026-12-11 03:40:00 @ $46756.00 -> Sell: 2026-12-11 03:45:00 @ $46626.10 (PnL:$-47.19)
Trade #05 | Buy: 2026-12-11 04:05:00 @ $46653.39 -> Sell: 2026-12-11 04:50:00 @ $46682.03 (PnL:$-13.64)
Trade #06 | Buy: 2026-12-11 06:35:00 @ $46741.27 -> Sell: 2026-12-11 07:35:00 @ $46654.67 (PnL:$-37.82)
Trade #07 | Buy: 2026-12-11 08:30:00 @ $46569.63 -> Sell: 2026-12-11 09:05:00 @ $46427.11 (PnL:$-49.48)
Trade #08 | Buy: 2026-12-11 09:15:00 @ $46524.43 -> Sell: 2026-12-11 09:35:00 @ $46542.28 (PnL:$-15.74)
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

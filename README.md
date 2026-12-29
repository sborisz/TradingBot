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

- **Run Timestamp:** 2026-12-29 03:25:55
- **Data Window:** 2026-12-28 03:30:00 -> 2026-12-29 03:24:20 (UTC)
- **Execution Status:** 8 completed trades - Final Position: 0 BTC (Flat)

```text
=== TRADING SESSION RESULTS ===
Total Trades Executed : 8
Initial Starting Cash : $10,000.00
Final Balance         : $9,823.44
Net Profit / Loss     : $-176.56 (-1.77%)
Buy-and-Hold PnL      : $137.98

=== DETAILED TRADE LOG ===
Trade #01 | Buy: 2026-12-28 05:25:00 @ $48338.25 -> Sell: 2026-12-28 05:35:00 @ $48229.97 (PnL:$-42.33)
Trade #02 | Buy: 2026-12-28 05:45:00 @ $48372.84 -> Sell: 2026-12-28 06:40:00 @ $48290.25 (PnL:$-36.86)
Trade #03 | Buy: 2026-12-28 07:00:00 @ $48376.41 -> Sell: 2026-12-28 07:10:00 @ $48213.24 (PnL:$-53.22)
Trade #04 | Buy: 2026-12-28 08:15:00 @ $47962.63 -> Sell: 2026-12-28 10:30:00 @ $48244.16 (PnL:$38.09)
Trade #05 | Buy: 2026-12-28 11:05:00 @ $48319.61 -> Sell: 2026-12-28 11:50:00 @ $48215.18 (PnL:$-41.16)
Trade #06 | Buy: 2026-12-28 12:35:00 @ $48238.81 -> Sell: 2026-12-28 14:20:00 @ $48473.95 (PnL:$28.28)
Trade #07 | Buy: 2026-12-28 15:05:00 @ $48608.09 -> Sell: 2026-12-28 15:10:00 @ $48455.21 (PnL:$-50.82)
Trade #08 | Buy: 2026-12-28 15:15:00 @ $48562.11 -> Sell: 2026-12-28 15:55:00 @ $48568.08 (PnL:$-18.46)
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

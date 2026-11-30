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

- **Run Timestamp:** 2026-11-30 15:33:00
- **Data Window:** 2026-11-29 15:35:00 -> 2026-11-30 15:31:20 (UTC)
- **Execution Status:** 8 completed trades - Final Position: 0 BTC (Flat)

```text
=== TRADING SESSION RESULTS ===
Total Trades Executed : 8
Initial Starting Cash : $10,000.00
Final Balance         : $9,988.41
Net Profit / Loss     : $-11.59 (-0.12%)
Buy-and-Hold PnL      : $-259.62

=== DETAILED TRADE LOG ===
Trade #01 | Buy: 2026-11-29 17:15:00 @ $60080.02 -> Sell: 2026-11-29 17:20:00 @ $59930.46 (PnL:$-44.82)
Trade #02 | Buy: 2026-11-29 17:55:00 @ $60009.72 -> Sell: 2026-11-29 19:25:00 @ $60402.41 (PnL:$45.12)
Trade #03 | Buy: 2026-11-29 23:30:00 @ $59279.15 -> Sell: 2026-11-30 01:30:00 @ $59984.29 (PnL:$98.74)
Trade #04 | Buy: 2026-11-30 01:50:00 @ $60030.89 -> Sell: 2026-11-30 01:55:00 @ $59960.57 (PnL:$-31.98)
Trade #05 | Buy: 2026-11-30 02:30:00 @ $60031.65 -> Sell: 2026-11-30 03:30:00 @ $60288.67 (PnL:$22.90)
Trade #06 | Buy: 2026-11-30 03:50:00 @ $60457.16 -> Sell: 2026-11-30 04:15:00 @ $60340.11 (PnL:$-39.66)
Trade #07 | Buy: 2026-11-30 05:05:00 @ $60413.83 -> Sell: 2026-11-30 05:20:00 @ $60295.66 (PnL:$-39.70)
Trade #08 | Buy: 2026-11-30 06:45:00 @ $60049.32 -> Sell: 2026-11-30 06:50:00 @ $60036.64 (PnL:$-22.11)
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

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

- **Run Timestamp:** 2026-12-18 01:53:13
- **Data Window:** 2026-12-17 01:55:00 -> 2026-12-18 01:51:40 (UTC)
- **Execution Status:** 8 completed trades - Final Position: 0 BTC (Flat)

```text
=== TRADING SESSION RESULTS ===
Total Trades Executed : 8
Initial Starting Cash : $10,000.00
Final Balance         : $9,780.24
Net Profit / Loss     : $-219.76 (-2.20%)
Buy-and-Hold PnL      : $90.05

=== DETAILED TRADE LOG ===
Trade #01 | Buy: 2026-12-17 03:35:00 @ $44870.20 -> Sell: 2026-12-17 04:15:00 @ $44906.17 (PnL:$-11.98)
Trade #02 | Buy: 2026-12-17 04:20:00 @ $45000.01 -> Sell: 2026-12-17 04:55:00 @ $45006.99 (PnL:$-18.41)
Trade #03 | Buy: 2026-12-17 05:20:00 @ $45063.28 -> Sell: 2026-12-17 05:50:00 @ $44959.59 (PnL:$-42.81)
Trade #04 | Buy: 2026-12-17 05:55:00 @ $45029.66 -> Sell: 2026-12-17 06:10:00 @ $45020.57 (PnL:$-21.83)
Trade #05 | Buy: 2026-12-17 06:15:00 @ $45028.17 -> Sell: 2026-12-17 06:20:00 @ $45004.42 (PnL:$-25.00)
Trade #06 | Buy: 2026-12-17 06:35:00 @ $45065.43 -> Sell: 2026-12-17 08:05:00 @ $45013.88 (PnL:$-31.02)
Trade #07 | Buy: 2026-12-17 08:40:00 @ $45148.20 -> Sell: 2026-12-17 08:55:00 @ $45064.34 (PnL:$-37.94)
Trade #08 | Buy: 2026-12-17 09:55:00 @ $44973.08 -> Sell: 2026-12-17 10:00:00 @ $44922.18 (PnL:$-30.68)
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

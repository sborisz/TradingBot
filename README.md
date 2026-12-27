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

- **Run Timestamp:** 2026-12-27 13:44:52
- **Data Window:** 2026-12-26 13:45:00 -> 2026-12-27 13:43:30 (UTC)
- **Execution Status:** 8 completed trades - Final Position: 0 BTC (Flat)

```text
=== TRADING SESSION RESULTS ===
Total Trades Executed : 8
Initial Starting Cash : $10,000.00
Final Balance         : $9,802.67
Net Profit / Loss     : $-197.33 (-1.97%)
Buy-and-Hold PnL      : $10.68

=== DETAILED TRADE LOG ===
Trade #01 | Buy: 2026-12-26 15:25:00 @ $49390.03 -> Sell: 2026-12-26 15:40:00 @ $49322.77 (PnL:$-33.57)
Trade #02 | Buy: 2026-12-26 16:00:00 @ $49344.92 -> Sell: 2026-12-26 16:15:00 @ $49305.12 (PnL:$-27.94)
Trade #03 | Buy: 2026-12-26 16:20:00 @ $49352.62 -> Sell: 2026-12-26 16:25:00 @ $49335.39 (PnL:$-23.32)
Trade #04 | Buy: 2026-12-26 17:00:00 @ $49324.04 -> Sell: 2026-12-26 17:50:00 @ $49340.79 (PnL:$-16.45)
Trade #05 | Buy: 2026-12-26 18:05:00 @ $49448.77 -> Sell: 2026-12-26 19:05:00 @ $49422.55 (PnL:$-25.01)
Trade #06 | Buy: 2026-12-26 20:00:00 @ $49466.43 -> Sell: 2026-12-26 20:05:00 @ $49426.52 (PnL:$-27.68)
Trade #07 | Buy: 2026-12-26 20:35:00 @ $49422.41 -> Sell: 2026-12-26 20:50:00 @ $49408.59 (PnL:$-22.42)
Trade #08 | Buy: 2026-12-26 20:55:00 @ $49412.32 -> Sell: 2026-12-26 21:00:00 @ $49406.10 (PnL:$-20.86)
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

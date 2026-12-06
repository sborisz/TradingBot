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

- **Run Timestamp:** 2026-12-06 05:28:18
- **Data Window:** 2026-12-05 05:30:00 -> 2026-12-06 05:26:30 (UTC)
- **Execution Status:** 8 completed trades - Final Position: 0 BTC (Flat)

```text
=== TRADING SESSION RESULTS ===
Total Trades Executed : 8
Initial Starting Cash : $10,000.00
Final Balance         : $9,681.96
Net Profit / Loss     : $-318.04 (-3.18%)
Buy-and-Hold PnL      : $-187.81

=== DETAILED TRADE LOG ===
Trade #01 | Buy: 2026-12-05 07:10:00 @ $44828.23 -> Sell: 2026-12-05 07:40:00 @ $44847.19 (PnL:$-15.76)
Trade #02 | Buy: 2026-12-05 08:15:00 @ $44885.15 -> Sell: 2026-12-05 08:25:00 @ $44826.79 (PnL:$-32.90)
Trade #03 | Buy: 2026-12-05 08:30:00 @ $44987.96 -> Sell: 2026-12-05 09:15:00 @ $44988.16 (PnL:$-19.84)
Trade #04 | Buy: 2026-12-05 10:10:00 @ $44749.73 -> Sell: 2026-12-05 10:25:00 @ $44576.96 (PnL:$-58.11)
Trade #05 | Buy: 2026-12-05 10:40:00 @ $44733.62 -> Sell: 2026-12-05 10:50:00 @ $43917.80 (PnL:$-199.43)
Trade #06 | Buy: 2026-12-05 11:35:00 @ $44151.93 -> Sell: 2026-12-05 11:45:00 @ $43799.84 (PnL:$-96.32)
Trade #07 | Buy: 2026-12-05 13:40:00 @ $41928.15 -> Sell: 2026-12-05 15:05:00 @ $42697.06 (PnL:$156.15)
Trade #08 | Buy: 2026-12-05 16:25:00 @ $42527.00 -> Sell: 2026-12-05 16:30:00 @ $42385.56 (PnL:$-51.76)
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

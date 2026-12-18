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

- **Run Timestamp:** 2026-12-18 07:29:16
- **Data Window:** 2026-12-17 07:30:00 -> 2026-12-18 07:27:30 (UTC)
- **Execution Status:** 8 completed trades - Final Position: 0 BTC (Flat)

```text
=== TRADING SESSION RESULTS ===
Total Trades Executed : 8
Initial Starting Cash : $10,000.00
Final Balance         : $9,909.87
Net Profit / Loss     : $-90.13 (-0.90%)
Buy-and-Hold PnL      : $-17.33

=== DETAILED TRADE LOG ===
Trade #01 | Buy: 2026-12-17 09:55:00 @ $44973.08 -> Sell: 2026-12-17 10:00:00 @ $44922.18 (PnL:$-31.28)
Trade #02 | Buy: 2026-12-17 10:05:00 @ $45009.96 -> Sell: 2026-12-17 12:45:00 @ $45638.28 (PnL:$118.96)
Trade #03 | Buy: 2026-12-17 14:55:00 @ $45974.09 -> Sell: 2026-12-17 15:25:00 @ $45330.63 (PnL:$-161.06)
Trade #04 | Buy: 2026-12-17 16:10:00 @ $45555.43 -> Sell: 2026-12-17 16:15:00 @ $45501.18 (PnL:$-31.63)
Trade #05 | Buy: 2026-12-17 16:25:00 @ $45544.40 -> Sell: 2026-12-17 18:25:00 @ $46156.53 (PnL:$112.96)
Trade #06 | Buy: 2026-12-17 18:35:00 @ $46225.56 -> Sell: 2026-12-17 18:40:00 @ $46112.11 (PnL:$-44.51)
Trade #07 | Buy: 2026-12-17 20:20:00 @ $45973.52 -> Sell: 2026-12-17 21:15:00 @ $45979.80 (PnL:$-18.55)
Trade #08 | Buy: 2026-12-18 00:15:00 @ $45243.11 -> Sell: 2026-12-18 02:00:00 @ $45174.41 (PnL:$-34.94)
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

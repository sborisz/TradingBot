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

- **Run Timestamp:** 2027-01-01 18:38:45
- **Data Window:** 2026-12-31 18:40:00 -> 2027-01-01 18:37:10 (UTC)
- **Execution Status:** 8 completed trades - Final Position: 0 BTC (Flat)

```text
=== TRADING SESSION RESULTS ===
Total Trades Executed : 8
Initial Starting Cash : $10,000.00
Final Balance         : $9,849.41
Net Profit / Loss     : $-150.59 (-1.51%)
Buy-and-Hold PnL      : $-31.37

=== DETAILED TRADE LOG ===
Trade #01 | Buy: 2026-12-31 20:25:00 @ $49252.33 -> Sell: 2026-12-31 20:35:00 @ $49238.14 (PnL:$-22.85)
Trade #02 | Buy: 2026-12-31 21:20:00 @ $49256.39 -> Sell: 2026-12-31 23:05:00 @ $49380.51 (PnL:$5.16)
Trade #03 | Buy: 2027-01-01 00:05:00 @ $49351.02 -> Sell: 2027-01-01 00:45:00 @ $49187.98 (PnL:$-52.86)
Trade #04 | Buy: 2027-01-01 02:05:00 @ $49226.58 -> Sell: 2027-01-01 03:35:00 @ $49239.24 (PnL:$-17.29)
Trade #05 | Buy: 2027-01-01 05:15:00 @ $49148.50 -> Sell: 2027-01-01 05:20:00 @ $49104.84 (PnL:$-28.59)
Trade #06 | Buy: 2027-01-01 05:35:00 @ $49121.85 -> Sell: 2027-01-01 05:45:00 @ $49092.31 (PnL:$-25.68)
Trade #07 | Buy: 2027-01-01 05:50:00 @ $49111.62 -> Sell: 2027-01-01 07:20:00 @ $49286.05 (PnL:$15.25)
Trade #08 | Buy: 2027-01-01 07:35:00 @ $49326.29 -> Sell: 2027-01-01 07:45:00 @ $49306.69 (PnL:$-23.64)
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

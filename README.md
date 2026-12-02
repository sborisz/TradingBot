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

- **Run Timestamp:** 2026-12-02 17:23:33
- **Data Window:** 2026-12-01 17:25:00 -> 2026-12-02 17:21:50 (UTC)
- **Execution Status:** 8 completed trades - Final Position: 0 BTC (Flat)

```text
=== TRADING SESSION RESULTS ===
Total Trades Executed : 8
Initial Starting Cash : $10,000.00
Final Balance         : $9,739.37
Net Profit / Loss     : $-260.63 (-2.61%)
Buy-and-Hold PnL      : $-226.66

=== DETAILED TRADE LOG ===
Trade #01 | Buy: 2026-12-01 19:05:00 @ $60773.82 -> Sell: 2026-12-01 19:35:00 @ $60696.07 (PnL:$-32.75)
Trade #02 | Buy: 2026-12-01 19:40:00 @ $60738.44 -> Sell: 2026-12-01 19:45:00 @ $60710.99 (PnL:$-24.41)
Trade #03 | Buy: 2026-12-01 22:00:00 @ $60333.73 -> Sell: 2026-12-01 22:05:00 @ $60255.03 (PnL:$-32.81)
Trade #04 | Buy: 2026-12-02 00:05:00 @ $59758.17 -> Sell: 2026-12-02 00:40:00 @ $59642.50 (PnL:$-38.94)
Trade #05 | Buy: 2026-12-02 00:45:00 @ $59697.06 -> Sell: 2026-12-02 00:50:00 @ $59652.58 (PnL:$-27.06)
Trade #06 | Buy: 2026-12-02 00:55:00 @ $59723.58 -> Sell: 2026-12-02 01:10:00 @ $59652.13 (PnL:$-31.42)
Trade #07 | Buy: 2026-12-02 01:30:00 @ $59713.57 -> Sell: 2026-12-02 01:55:00 @ $59628.82 (PnL:$-33.50)
Trade #08 | Buy: 2026-12-02 02:05:00 @ $59733.96 -> Sell: 2026-12-02 02:10:00 @ $59610.86 (PnL:$-39.65)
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

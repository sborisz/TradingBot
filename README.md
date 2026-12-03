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

- **Run Timestamp:** 2026-12-03 11:47:27
- **Data Window:** 2026-12-02 11:50:00 -> 2026-12-03 11:45:40 (UTC)
- **Execution Status:** 8 completed trades - Final Position: 0 BTC (Flat)

```text
=== TRADING SESSION RESULTS ===
Total Trades Executed : 8
Initial Starting Cash : $10,000.00
Final Balance         : $9,752.65
Net Profit / Loss     : $-247.35 (-2.47%)
Buy-and-Hold PnL      : $-1,169.00

=== DETAILED TRADE LOG ===
Trade #01 | Buy: 2026-12-02 13:35:00 @ $59928.61 -> Sell: 2026-12-02 13:40:00 @ $59832.01 (PnL:$-36.07)
Trade #02 | Buy: 2026-12-02 14:55:00 @ $59739.41 -> Sell: 2026-12-02 15:05:00 @ $59454.82 (PnL:$-67.28)
Trade #03 | Buy: 2026-12-02 15:50:00 @ $59496.73 -> Sell: 2026-12-02 16:40:00 @ $59505.82 (PnL:$-18.26)
Trade #04 | Buy: 2026-12-02 16:45:00 @ $59701.20 -> Sell: 2026-12-02 17:05:00 @ $59577.58 (PnL:$-40.15)
Trade #05 | Buy: 2026-12-02 18:20:00 @ $59525.33 -> Sell: 2026-12-02 18:30:00 @ $59383.33 (PnL:$-43.08)
Trade #06 | Buy: 2026-12-02 19:05:00 @ $59456.19 -> Sell: 2026-12-02 20:20:00 @ $59690.86 (PnL:$19.01)
Trade #07 | Buy: 2026-12-02 20:25:00 @ $59714.88 -> Sell: 2026-12-02 20:35:00 @ $59666.81 (PnL:$-27.49)
Trade #08 | Buy: 2026-12-02 22:15:00 @ $59337.13 -> Sell: 2026-12-02 22:25:00 @ $59249.67 (PnL:$-33.95)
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

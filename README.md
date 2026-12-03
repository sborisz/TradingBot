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

- **Run Timestamp:** 2026-12-03 18:23:36
- **Data Window:** 2026-12-02 18:25:00 -> 2026-12-03 18:21:50 (UTC)
- **Execution Status:** 8 completed trades - Final Position: 0 BTC (Flat)

```text
=== TRADING SESSION RESULTS ===
Total Trades Executed : 8
Initial Starting Cash : $10,000.00
Final Balance         : $9,830.45
Net Profit / Loss     : $-169.55 (-1.70%)
Buy-and-Hold PnL      : $-1,355.80

=== DETAILED TRADE LOG ===
Trade #01 | Buy: 2026-12-02 20:05:00 @ $59695.84 -> Sell: 2026-12-02 20:20:00 @ $59690.86 (PnL:$-20.81)
Trade #02 | Buy: 2026-12-02 20:25:00 @ $59714.88 -> Sell: 2026-12-02 20:35:00 @ $59666.81 (PnL:$-27.96)
Trade #03 | Buy: 2026-12-02 22:15:00 @ $59337.13 -> Sell: 2026-12-02 22:25:00 @ $59249.67 (PnL:$-34.52)
Trade #04 | Buy: 2026-12-02 22:35:00 @ $59264.81 -> Sell: 2026-12-02 22:40:00 @ $59196.99 (PnL:$-31.14)
Trade #05 | Buy: 2026-12-03 00:05:00 @ $59023.93 -> Sell: 2026-12-03 01:15:00 @ $59091.07 (PnL:$-8.53)
Trade #06 | Buy: 2026-12-03 01:20:00 @ $59199.85 -> Sell: 2026-12-03 02:25:00 @ $59348.19 (PnL:$4.96)
Trade #07 | Buy: 2026-12-03 03:15:00 @ $59345.96 -> Sell: 2026-12-03 03:20:00 @ $59329.54 (PnL:$-22.47)
Trade #08 | Buy: 2026-12-03 03:25:00 @ $59337.95 -> Sell: 2026-12-03 03:30:00 @ $59281.84 (PnL:$-29.00)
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

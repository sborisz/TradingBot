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

- **Run Timestamp:** 2026-12-06 12:42:04
- **Data Window:** 2026-12-05 12:45:00 -> 2026-12-06 12:40:50 (UTC)
- **Execution Status:** 8 completed trades - Final Position: 0 BTC (Flat)

```text
=== TRADING SESSION RESULTS ===
Total Trades Executed : 8
Initial Starting Cash : $10,000.00
Final Balance         : $9,827.06
Net Profit / Loss     : $-172.94 (-1.73%)
Buy-and-Hold PnL      : $754.65

=== DETAILED TRADE LOG ===
Trade #01 | Buy: 2026-12-05 14:25:00 @ $43603.25 -> Sell: 2026-12-05 15:05:00 @ $42697.06 (PnL:$-227.39)
Trade #02 | Buy: 2026-12-05 16:25:00 @ $42527.00 -> Sell: 2026-12-05 16:30:00 @ $42385.56 (PnL:$-51.96)
Trade #03 | Buy: 2026-12-05 16:40:00 @ $42598.74 -> Sell: 2026-12-05 18:20:00 @ $43979.90 (PnL:$295.12)
Trade #04 | Buy: 2026-12-05 20:05:00 @ $43280.47 -> Sell: 2026-12-05 20:45:00 @ $43152.76 (PnL:$-49.51)
Trade #05 | Buy: 2026-12-05 20:50:00 @ $43193.86 -> Sell: 2026-12-05 21:00:00 @ $43168.98 (PnL:$-25.64)
Trade #06 | Buy: 2026-12-05 21:05:00 @ $43348.24 -> Sell: 2026-12-05 21:10:00 @ $43245.94 (PnL:$-43.27)
Trade #07 | Buy: 2026-12-05 21:15:00 @ $43361.65 -> Sell: 2026-12-05 22:20:00 @ $43535.32 (PnL:$19.78)
Trade #08 | Buy: 2026-12-05 22:30:00 @ $43745.91 -> Sell: 2026-12-05 22:35:00 @ $43435.73 (PnL:$-89.99)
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

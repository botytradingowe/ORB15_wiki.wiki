# 📋 Full Input Parameters Reference

This page provides a detailed technical breakdown of every setting available in **ORB_EA v1.26**. The EA is designed to trade breakouts of the opening range with advanced risk management and volatility filtering.

---

## 🔑 License & System
Settings used for EA activation and identification.

* **License key**: Your unique activation code.
* **Product ID / License File**: Internal system variables used for verification (do not modify).
* **desc1 / desc2 / desc3**: Labels displayed in the "Inputs" tab for versioning and branding purposes.

---

## ⚙️ Main Settings
These parameters control the core execution engine and trade identification.

| Variable | Extended Technical Description | Default |
| :--- | :--- | :--- |
| **Risk % per trade** | The percentage of the `initialBalance` used to calculate the lot size. If the Stop Loss is hit, the loss will equal this percentage of the defined balance. | 0.1 |
| **Initial balance** | The static balance amount used for risk calculations. This allows for consistent lot sizing regardless of current floating equity or withdrawals. | 5000.0 |
| **EA Unique Magic Number** | A unique ID that allows the EA to track and manage its own positions independently from other bots or manual trades. | 9705 |
| **Block opposite side** | If `true`, the EA will only take the first breakout of the day (Buy or Sell). It prevents "sawing" where a failed buy immediately triggers a sell. | true |
| **Max spread allowed** | The maximum allowed distance between Bid and Ask (in points) at the moment of trade execution. If the spread is higher, the trade is skipped. | 0 |
| **Min ORB range size** | The minimum required height (High to Low) of the opening range in points. If the market is too quiet and the range is too small, no trades will be opened. | 0.0 |
| **Close prev positions** | When set to `true`, the EA will automatically close any remaining positions from previous days or signals before opening a new one. | true |
| **Target equity pass** | A fixed equity amount. Once the account equity reaches this value, the EA will stop trading and close all positions (Goal seeker). | 0.0 |
| **SL safety margin** | A buffer (in points) added to the Stop Loss level (usually the opposite side of the range) to protect against minor price spikes. | 20 |
| **Entry safety margin** | A buffer (in points) that price must exceed beyond the range high/low to trigger an entry, helping to avoid "fakeouts". | 0 |

---

## 🕒 ORB - Opening Range Settings


* **Range start hour**: The hour (Server Time) when the EA starts defining the range boundaries.
* **Range start minute**: The exact minute the range calculation begins.
* **Breakout detection TF**: The timeframe used to monitor price action. For example, on M15, the EA will look for candle behavior relative to the range on the 15-minute chart.

---

## 🚪 Exit Settings
Rules for closing positions based on time or specific conditions.

* **Exit hour - close positions**: The hour (Server Time) at which the EA will forcefully close all active trades to avoid overnight risk.
* **Eard exit minute**: The specific minute for the daily hard-exit.
* **Close only if in profit**: If `true`, the time-based exit will ignore trades that are currently in a loss, allowing them more time to reach TP or SL.

---

## 🎯 Take Profit & Lot Sizing
* **Take Profit (R-to-R)**: Sets the profit target as a multiple of the initial risk. A value of `2.0` means the EA aims for a profit twice the size of the Stop Loss.
* **Lot size divisor**: A crucial setting for Indices (GER40) or Gold. It divides the calculated lot size to match contract specifications of different brokers (e.g., if lots are 10x too big, set to 10.0).

---

## 🛡️ Break Even & Partial Close
### Break Even (BE)
* **Enable Break Even**: Automatically moves the Stop Loss to the entry price once the trade reaches a certain profit level.
* **Move SL to BE at X R-to-R**: The profit threshold (in Risk-to-Reward) required to move the SL to Break Even. (e.g., `1.5` means 150% of the risk).

### Partial Close (PC)
* **Enable Partial Close**: Allows taking "money off the table" before the final TP is hit.
* **Trigger PC at X R-to-R**: The reward level where the partial exit occurs.
* **Fraction to close**: The portion of the trade to close (e.g., `0.6` will close 60% of the initial lot size).
* **Only one partial per trade**: Ensures the partial close logic only executes once per session.

---

## 📊 ATR Volatility Filter
This filter ensures that the Opening Range is "healthy" compared to recent market volatility.

| Variable | Description |
| :--- | :--- |
| **Enable ATR Filter** | Toggles the volatility check. |
| **ATR Timeframe** | The timeframe used to calculate the Average True Range (e.g., M15). |
| **ATR Period** | The number of candles used for the ATR average (Standard: 14). |
| **Min ATR Multiplier** | Range must be > (ATR * Multiplier). Ensures there is enough volatility to move the price. |
| **Max ATR Multiplier** | Range must be < (ATR * Multiplier). Prevents entering after the market has already "exhausted" its move. |

---

## 🏆 Challenge & Tester
* **Pass target % / Loss limit %**: Equity-based protection designed for Prop Firm challenges (e.g., FTMO, Blue Guardian). Stops trading if the daily/total limit is reached.
* **Tester Delay Weeks**: Skips the beginning of a backtest period by `X` weeks to account for warm-up periods.
* **Max/Min equity stop**: Hard stops for the Strategy Tester to end the simulation once a target or ruin point is hit.
* **Enable candle trailing**: If `true`, the Stop Loss will follow the Low (for Buys) or High (for Sells) of each newly closed candle.
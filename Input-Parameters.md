# Input Parameters - ORB_EA v1.26

Detailed description of all external variables available in the Expert Advisor.

---

## ⚙️ Main Settings
| Variable | Description | Default |
| :--- | :--- | :--- |
| **RiskPercent** | Risk % per trade based on `initialBalance`. | 0.1 |
| **initialBalance** | Reference balance for lot calculation. | 5000.0 |
| **InpOnlyOneSide** | If `true`, blocks opposite trades after the first entry. | true |
| **InpSafeMarginSL** | SL safety margin in points. | 20 |

## 🕒 Opening Range (ORB15)
* **Range start hour/min:** Time when the range calculation begins.
* **Breakout detection Timeframe:** Period used to confirm the breakout (Standard: M15).

## 💰 Profit & Exit
> [!TIP]
> Use `InpTakeProfit` to set your target as a Reward-to-Risk ratio (e.g., 2.0 means twice your risk).

| Variable | Description | Value |
| :--- | :--- | :--- |
| **Exit_Hour** | Hour to close all trades. | 21 |
| **InpMoveToBE** | Enables Break Even logic. | true |
| **BE_Trigger_R** | R-to-R level to move SL to Entry. | 1.5 |

## 🛡️ Risk Control & Challenges
* **EquityProfitPercent:** Target % to stop trading (Challenge Pass).
* **EquityLossPercent:** Maximum % loss limit (Challenge Fail).
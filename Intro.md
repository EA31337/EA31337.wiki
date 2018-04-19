The EA31337 trading robot is taking the currency trading on the next level by providing coordinated multi-timeframe algorithms which makes the trading 24/7 very simple experience.

## Features

-   Over 30 optimized strategies to choose from, coordinated and working as one single algorithm to analyze market on multiple timeframes at the same time (M1-M30).
-   Over 30 major technical indicators analyzed in real time (on every single tick).
-   Risk Ratio manages automatically your risk given your current equity/balance and the market conditions.
-   Exceptional number of customizable user parameters (over 300).
-   Task scheduler which queues and re-trades the rejected trades due to high volatility or broker requotes.
-   Trade prioritiser prioritise trading according to high demand or market limits.

## Parameters

The EA provides the following basic params:

### **Trade**

-   **Max orders, Max orders per type** - Sets the limit of total or
    per-strategy orders to open. Set 0 for auto, so it knows exactly how
    many trades to open given your balance, number of trades, Stop Out
    levels and market conditions (see: Risk Ratio).
-   **Lot size** - Sets a lot size of order to trade. Set 0 for auto
    calculation based on your equity/balance ratio.
-   **InitNoOfDaysToWarmUp** - Warm-up period in days to reduce lot
    size. Helps to protect balance against unknown market conditions.
-   **Max take profit/stop loss -** Limits when to close the order with
    profit or loss.
-   **Trend method**- Method of calculating the current trend for the
    trades.
-   **Min pip gap**- Min gap between trades per strategy.
-   **Tick ignore method**- Sets method for ignoring certain ticks.
-   **CloseOrderAfterXHours** - Sets number of hours after profitable
    trades are closed (negative number includes non-profitable trades).

### **Profit and loss**

-   **Max Take profit/Max Stop loss** - Limits when to close the order
    with profit or loss (in pips).
-   **TrailingStop/TrailingProfit** - Extra trailing stops
-   **TrailingStopAddPerMinute** - Decrease trail stop per minute
    (pip/min)

### **Risk**

-   **Risk margin per order/in total** - Limits trade risk in %.
-   **Risk ratio -** If set to 0, it automatically calculates your risk
    given your current equity/balance and market conditions.
-   **Risk margin -** Sets the risk of the margin in percentage which
    you want to risk per each trade. Set 0 for auto.
-   **Min/Max profit factor per strategy**- Sets min/max required profit
    factor of strategy to trade. If the limit is reached, it disables
    non-successful strategies.

### **Boosting**

-   **Boosting: by trend factor, by the best daily/weekly/monthly strategy**- Activates lot size boosting by its profit factor or the most successful strategies over certain period.

### **User conditions**

- **Account conditions** - Invokes condition-based user configurable actions on certain account or market conditions (e.g. close profitable orders on high equity or before margin call happens).

### **Strategies**

- **Strategy-based Signal Methods -** Unique filtering system which enhances technical indicators and trades only on successful market conditions. and many other params (over 300)

For more details see: [[Basic params]].
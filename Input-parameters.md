
## Parameters

The EA provides the following basic input parameters.

### Common

The following common parameters are shared across all versions.

-   *Strategy on M(X)* (enum) - Activates the selected strategy on the given timeframe.
-   *Lot size* (float) - Sets a size for each newly opened orders/positions (trading volume).
    Default 0 for auto calculation based on the available account's margin.
-   *Max margin to risk* (float) - Sets percentage of account's margin to risk. When reached, no new orders are opened.
-   *Log level* (enum) - Sets verbosity level of printed/logged messages.
-   *Display EA details on chart* - Whether to print EA's messages on the current chart.
-   *EA's magic number* - Unique number assigned to EA's strategies. Change this when running multiple EAs on the same account.

### Filters (Advanced & Rider)

The following shared parameters are mostly used in *Advanced* and *Rider*.

-   *Signal open filter* (int) - Sets a trading open signal filter for all strategies.

    - 0 - disabled
    - 1 - avoid opening multiple trades in the same strategy's candle
    - 2 - open trades only with the main trend
    - 4 - open trades when price is above pivot point of the current strategy's candle
    - 8 - do not open trades when there are opposite active trades (hedging)
    - 16 - open trades only on candle's peak prices
    - 32 - do not open trades when there are better one already opened in the same direction
    - 64 - do not open trades when account's equity is lower than 1%
    - -64 - do not open trades when account's equity is higher than 1%

-   *Signal close filter* (int) - Sets a trading close signal filter for all strategies. When 0, filter is disabled.
-   *Signal time filter* (int) - Sets a market hours trading filter for all strategies. When 0, filter is disabled.
-   *Signal strategy filter* (int) - Sets a strategy filter for additional signal verification. When 0, filter is disabled.
-   *Signal tick filter* (int) - Sets a tick filter (which ticks should be processed). When 0, filter is disabled.

Notes:

- To combine filters, set the sum (e.g. 3 will apply 1 and 2 at once). 
- Signal filters applies to each strategy separately.
- To negate open and close filters, set the negative number instead.

### Tasks (Advanced & Rider)

The following condition-action based tasks parameters are used in *Advanced* and *Rider*.

-   *X: Task's condition* (enum) - Sets a condition to check.
-   *X: Task's to execute* (enum) - Sets an action to execute when the above condition is met.

For example, you can configure a task to close all active orders when account's equity reaches 1%,
however it's not a good idea when you're running multiple robots on the same account.

### Advanced specific

The following parameters are *Advanced* specific.

-   *EA's Stops on M(X)* (enum) - Overrides trailing stop method to be controlled by the given strategy for the given timeframe.
-   *Close loss* (float) - Sets a maximum fixed closing loss (in pips) for all open orders
    (not related to stop-loss dynamic values).
-   *Close profit* (float) - Sets a maximum fixed closing profit (in pips) for all open orders
    (not related to take-profit dynamic values).
-   *Close time* (int) - Sets a closing time for all opened orders. When value is positive, the value is set in minutes,
    when negative - in number of bars.

### Rider specific

The following parameters are *Rider* specific.

-   *Stop loss strategy* (enum) - Sets trailing stop method to be controlled by the given strategy.
-   *Stop loss timeframe* (enum) - Sets a timeframe for the selected trailing stop.
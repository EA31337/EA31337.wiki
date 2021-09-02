
## Parameters

The EA provides the following basic input parameters.

### Common

The following common parameters are shared across all versions.

-   *Strategy on M(X)* (enum) - Activates the selected strategy on the given timeframe.
-   *Lot size* (float) - Sets a size for each newly opened orders/positions (trading volume).
    Default 0 for auto calculation based on the available account's margin.
-   *Signal open filter* (int) - Sets a trading open signal for all strategies. When 0, filter is disabled.
-   *Max margin to risk* (float) - Sets percentage of account's margin to risk. When reached, no new orders are opened.
-   *Log level* (enum) - Sets verbosity level of printed/logged messages.
-   *Display EA details on chart* - Whether to print EA's messages on the current chart.
-   *EA's magic number* - Unique number assigned to EA's strategies. Change this when running multiple EAs on the same account.

### Actions (Advanced & Rider)

The following condition-action parameters are used in *Advanced* and *Rider*.

-   *Action's condition* (enum) - Sets a condition to check.
-   *Action's to execute* (enum) - Sets an action to execute when above condition is met.

For example, you can configure condition-action parameters to close all active orders when account's equity reaches 1%,
however it's not a good idea when you're running multiple robots on the same account.

### Advanced (Advanced & Rider)

The following shared parameters are used in *Advanced* and *Rider*.

-   *Signal close filter* (int) - Sets a trading close signal for all strategies. When 0, filter is disabled.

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
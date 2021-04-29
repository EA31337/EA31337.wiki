
## Parameters

The EA provides the following basic input parameters.

### Common

The following common parameters are shared across all versions.

-   *Strategy on M(X)* (enum) - Activates the selected strategy on the given timeframe.
-   *Lot size* (float) - Sets a size for each newly opened orders/positions (trading volume). Default 0 for auto calculation based on the available account's margin.
-   *Signal open filter* (int) - Sets a trading open signal for all strategies. When 0, filter is disabled.
-   *Max margin to risk* (float) - Sets percentage of account's margin to risk. When reached, no new orders are opened.
-   *Log level* (enum) - Sets verbosity level of printed/logged messages.
-   *Display EA details on chart* - Whether to print EA's messages on the current chart.
-   *EA's magic number* - Unique number assigned to EA's strategies. Change this when running multiple EAs on the same account.

### Advanced

The following parameters are *Advanced* specific.

-   *EA's Stops on M(X)* (enum) - Overrides trailing stop method to be controlled by the given strategy for the given timeframe.
-   *Close time* (int) - Sets a closing time for all opened orders. When value is positive, the value is set in minutes, when negative - in number of bars.

### Rider

The following parameters are *Rider* specific.

-   *Stop loss* (enum) - Sets trailing stop method to be controlled by the given strategy for all timeframes.

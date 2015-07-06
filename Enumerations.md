## Enumerations

### Default

- ENUM_MA_METHOD values:
  - 0: MODE_SMA (Simple averaging)
  - 1: MODE_EMA (Exponential averaging)
  - 2: MODE_SMMA (Smoothed averaging)
  - 3: MODE_LWMA (Linear-weighted averaging)

- ENUM_APPLIED_PRICE values:
  - 0: PRICE_CLOSE (Close price)
  - 1: PRICE_OPEN (Open price)
  - 2: PRICE_HIGH (The maximum price for the period)
  - 3: PRICE_LOW (The minimum price for the period)
  - 4: PRICE_MEDIAN (Median price, (high + low)/2
  - 5: PRICE_TYPICAL (Typical price, (high + low + close)/3
  - 6: PRICE_WEIGHTED (Average price, (high + low + close + close)/4

- Trade operation:
  - 0: OP_BUY (Buy operation)
  - 1: OP_SELL (Sell operation)
  - 2: OP_BUYLIMIT (Buy limit pending order)
  - 3: OP_SELLLIMIT (Sell limit pending order)
  - 4: OP_BUYSTOP (Buy stop pending order)
  - 5: OP_SELLSTOP (Sell stop pending order)

### Custom

Trailing types:

	enum ENUM_TRAIL_TYPE {
	  T_NONE           =  0, // None
	  T_FIXED          =  1, // Fixed
	  T_MA_F_PREV      =  2, // MA Fast Prev
	  T_MA_F_FAR       =  3, // MA Fast Far
	  T_MA_F_LOW       =  4, // MA Fast Low
	  T_MA_F_TRAIL     =  5, // MA Fast+Trail
	  T_MA_F_FAR_TRAIL =  6, // MA Far+Trail
	  T_MA_M           =  7, // MA Med
	  T_MA_M_FAR       =  8, // MA Med Far
	  T_MA_M_LOW       =  9, // MA Med Low
	  T_MA_M_TRAIL     = 10, // MA Med+Trail
	  T_MA_M_FAR_TRAIL = 11, // MA Med Far+Trail
	  T_MA_S           = 12, // MA Slow
	  T_MA_S_FAR       = 13, // MA Slow Far
	  T_MA_S_TRAIL     = 14, // MA Slow+Trail
	  T_MA_LOWEST      = 15, // MA Lowest
	  T_SAR            = 16, // SAR
	  T_SAR_LOW        = 17, // SAR Low
	  T_BANDS          = 18, // Bands
	  T_BANDS_LOW      = 19, // Bands Low
	  T_ENVELOPES      = 20, // Envelopes
	};
 
 Account conditions:
 
    enum ENUM_ACC_CONDITION {
      C_ACC_NONE,         // None (inactive)
      C_EQUITY_50PC_HIGH, // Equity 50% high
      C_EQUITY_20PC_HIGH, // Equity 20% high
      C_EQUITY_10PC_HIGH, // Equity 10% high
      C_EQUITY_10PC_LOW,  // Equity 10% low
      C_EQUITY_20PC_LOW,  // Equity 20% low
      C_EQUITY_50PC_LOW   // Equity 50% low
    };
    
 Available actions:
 
    enum ENUM_ACTION_TYPE {
      A_NONE                   =  0, // None
      A_CLOSE_ORDER_PROFIT     =  1, // Close order profit
      A_CLOSE_ORDER_LOSS       =  2, // Close order loss
      A_CLOSE_ALL_ORDER_PROFIT =  3, // Close all profit
      A_CLOSE_ALL_ORDER_LOSS   =  4, // Close all loss
      A_CLOSE_ALL_ORDER_BUY    =  5, // Close all buy
      A_CLOSE_ALL_ORDER_SELL   =  6, // Close all sell
      A_CLOSE_ALL_ORDERS       =  7, // Close all!
      A_ORDER_STOPS_DECREASE   =  8, // Decrease loss stops (not implemented yet)
      A_ORDER_PROFIT_DECREASE  =  9, // Decrease profit stops (not implemented yet)
    };
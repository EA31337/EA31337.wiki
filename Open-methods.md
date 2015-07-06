- MA1_OpenMethod (bitwise int), valid range: 0-255.
- MA5_OpenMethod (bitwise int), valid range: 0-255.
- MA15_OpenMethod (bitwise int), valid range: 0-255.
- MA30_OpenMethod (bitwise int), valid range: 0-255.

  Open method for each timeframe to consider the trade signal. The following bitwise methods are used:

  - 0 (default): `ma_fast[period][CURR] < or > ma_medium[period][CURR] + open_level`
  - 1: `ma_fast[period][CURR] < or > ma_slow[period][CURR] + open_level`
  - 2: `ma_medium[period][CURR] < or > ma_slow[period][CURR]`
  - 4: `ma_slow[period][CURR] < or > ma_slow[period][PREV]`
  - 8: `ma_fast[period][CURR] < or > ma_fast[period][PREV]`
  - 16: `ma_fast[period][CURR] - ma_medium[period][CURR] < or > ma_medium[period][CURR] - ma_slow[period][CURR]`
  - 32: `Open[CURR] < or > Close[PREV]`
  - 64: `ma_medium[period][PREV] < or > ma_slow[period][PREV] || ma_medium[period][FAR] < or > ma_slow[period][FAR]`
  - 128: MA is not on buy/sell on M30
  
  For instance to use method 0, 4 and 8 together you set the value to 12 (0+4+8).

- MACD1_OpenMethod (int), valid range: 0-31.
- MACD5_OpenMethod (int), valid range: 0-31.
- MACD15_OpenMethod int), valid range: 0-31.
- MACD30_OpenMethod (int), valid range: 0-31.

  Open method for each timeframe to consider the trade signal. The following bitwise methods are used:
  
  - 0 (default): macd[period][CURR] > macd_signal[period][CURR]
  - 1: macd[period][PREV] < or > macd_signal[period][PREV]
  - 2: macd[period][CURR] < or > 0
  - 4: ma_medium[period][CURR] < or > ma_medium[period][PREV]
  - 8: MathAbs(macd[period][CURR]) < or > open_level
  - 16: ma_fast[period][CURR] < or > ma_fast[period][PREV]

- RSI1_OpenMethod (bitwise int), valid range: 0-255.
- RSI5_OpenMethod (bitwise int), valid range: 0-255.
- RSI15_OpenMethod (bitwise int), valid range: 0-255.
- RSI30_OpenMethod (bitwise int), valid range: 0-255.

  Open method for each timeframe to consider the trade signal. The following bitwise methods are used:

  - 0 (default): `rsi[period][CURR] <= (50 - open_level)`
  - 1: `rsi[period][CURR] < or > rsi[period][PREV]`
  - 2: `rsi[period][PREV] < or > rsi[period][FAR]`
  - 4: `rsi[period][PREV] < or > (50 - open_level)`
  - 8: `rsi[period][FAR] < or > (50 - open_level)`
  - 16: `rsi[period][CURR] - rsi[period][PREV] < or > rsi[period][PREV] - rsi[period][FAR]`
  - 32: `Open[CURR] < or > Close[PREV]`
  - 64: `rsi[period][FAR] < or > 50`
  - 128: Opposite RSI is not on sell or buy on M30.

- SAR1_OpenMethod (bitwise int), valid range: 0-127
- SAR5_OpenMethod (bitwise int), valid range: 0-127
- SAR15_OpenMethod (bitwise int), valid range: 0-127
- SAR30_OpenMethod (bitwise int), valid range: 0-127

  Open method for each timeframe to consider the trade signal. The following bitwise methods are used:

  - 0 (default): `sar[period][CURR] + gap < or > Open[CURR]` or `sar[period][PREV] + gap < or > Open[PREV]`;
  - 1: `sar[period][PREV] - gap < or > Ask`;
  - 2: `sar[period][CURR] < or > sar[period][PREV]`;
  - 4: `sar[period][CURR] - sar[period][PREV] <= or => sar[period][PREV] - sar[period][FAR]`
  - 8: `sar[period][FAR] < or > Ask price`
  - 16: `Close[CURR] < or > Close[PREV]`
  - 32: `sar[period][PREV] < or > Close[PREV]`
  - 64: `sar[period][PREV] < or > Open[PREV]`

- Bands1_OpenMethod (int), valid range: 0-512
- Bands5_OpenMethod (int), valid range: 0-512
- Bands15_OpenMethod (int), valid range: 0-512
- Bands30_OpenMethod (int), valid range: 0-512

  Open method for each timeframe to consider the trade signal. The following bitwise methods are used:

  - 0 (default): `Low[CURR] < or > bands[period][CURR][MODE_LOWER]` or `Low[PREV] < or > bands[period][PREV][MODE_LOWER]`
  - 1: `Close[PREV] < or > bands[period][CURR][MODE_LOWER]`;
  - 2: `Close[CURR] < or > bands[period][CURR][MODE_LOWER]`;
  - 4: `bands[period][CURR][MODE_MAIN] <= or => bands[period][PREV][MODE_MAIN]` and `bands[period][PREV][MODE_MAIN] <= or => bands[period][FAR][MODE_MAIN]`;
  - 8: `bands[period][CURR][MODE_MAIN] < or > bands[period][PREV][MODE_MAIN]`;
  - 16: `bands[period][CURR][MODE_UPPER] >= bands[period][PREV][MODE_UPPER]` or `bands[period][CURR][MODE_LOWER] <= bands[period][PREV][MODE_LOWER]`;
  - 32: `bands[period][CURR][MODE_UPPER] <= bands[period][PREV][MODE_UPPER]` or `bands[period][CURR][MODE_LOWER] >= bands[period][PREV][MODE_LOWER]`;
  - 64: `Ask price < or > bands[period][CURR][MODE_LOWER]`;
  - 128: `Ask price < or > bands[period][CURR][MODE_MAIN]`;
  - 256: Opposite bands are not on sell or buy on M30.
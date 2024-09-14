## Broker recommendations

- **Invest Wisely**: Start with smaller investments; scale up only when satisfied with performance.
- **Platform Preference**: Prefer brokers supporting MetaTrader 5 for its enhanced reliability over MetaTrader 4.
- **Research**: Check broker reviews on platforms like Trustpilot or Forex Peace Army (FPA) before investing.
- **Select**: Opt for brokers with consistently low spreads and no manipulative trade interventions.
- **Security**: Never share your account credentials. Keep them secure.
- **Test Withdrawals**: Early on, test the withdrawal process to ensure it's smooth, even with small amounts.
- **Trading Options**: Use brokers that allow micro lots and hedging.
- **Reputation**: Stick to well-established and reputable brokers.
- **Regulation**: Only use brokers regulated by recognized authorities like the FCA or equivalent.
- **Scam Awareness**: Be vigilant about potential scam brokers.

## General recommendations

- **Caution**: Remember, Forex trading can lead to rapid losses due to its high liquidity and volatility.
- **Patience**: Avoid rushing into trades; patience often leads to better outcomes.
- **Realistic Goals**: Set achievable trading goals to manage expectations.
- **Opportunity**: Wait for clear opportunities that match your trading strategy.

## EA recommendations

- **Backtesting**: Rigorously backtest parameter changes prior to committing capital. Always backtest with your broker's data using variable spreads.
- **Demo Testing**: Run new configurations in demo accounts for weeks before live trading.
- **Education**: Invest time in learning EA functionalities before use.
- **EA Conflicts**: Avoid running multiple EAs on the same account to prevent interference.
- **Monitoring**: Keep an eye on accounts with high spreads (>2 pips) or volatility. In addition, slow networks or short disruptions may significantly impact the performance.
- **Operational Continuity**: Run EAs on a VPS for uninterrupted 24/7 operation, not on personal devices that require shutdowns.
- **Optimization**: By default EA31337 is optimized for EURUSD; other pairs or different parameters require separate optimization.
- **Performance Review**: If an EA underperforms for weeks, reassess settings and re-optimize.
- **Position Sizing**: Use default EA's auto-position sizing to allow organic growth with your account.
- **Parameter Changes**: Avoid changing EA settings without thorough backtesting.
- **Risk Management**: Resist increasing lot sizes or risk parameters during winning streaks.

## Market recommendations

- **Currency Pairs**: Focus on major, liquid pairs like EURUSD or EURGBP.
- **News Events**: Refrain from trading during major economic announcements.
- **Spreads**: It is not recommended to run EA with the default parameters on symbol pairs with spread above 2 pips. You need to optimize it first.
- **Volatility**: Be cautious of spread widening and increased volatility during news events.

## Platform recommendations

- **Platform Choice**: Prefer MetaTrader 5 for its improved backtesting and optimization capabilities.
- **Timeframe**: You can use any timeframe, however minimize switching between timeframes on MT4/5 to prevent unnecessary EA reloads.

## VPS

- **Auto-Start**: Configure your platform and EA to start automatically post-reboot.
- **Connectivity**: Ensure your VPS has a stable, low-latency connection to your broker's server.
- **Location**: Test different VPS locations and choose the one with the lowest latency to your broker (check for ping responses).
- **Quality**: Select a VPS provider known for reliability and speed.
- **Regular Checks**: Regularly verify that your VPS, platform, and EA are functioning correctly.
- **System Settings**: Disable automatic OS reboots that could interrupt trading.

----

Read next: [[IMPORTANT NOTES]]
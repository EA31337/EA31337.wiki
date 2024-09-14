## Broker recommendations

Recommendations when dealing with Forex brokers:

- Check reviews about your broker at Trustpilot or FPA (Forex Peace Army).
- Choose a broker with steady, low spreads and no trade interventions.
- Do not invest 100% of your funds, start small. Once you're happy, add more.
- Do not share your broker's account credentials with anyone. Keep it safe.
- Ideally use broker with support for MetaTrader 5 over 4 for more reliability.
- Test withdrawal procedure with your broker as soon as you can to avoid surprises. Even for small amounts.
- Use a broker permitting micro lots and hedged positions.
- Use only established and well-known brokers.
- Use regulated brokers only (e.g. FCA-regulated or similar, depending on your country).
- Watch out for scam brokers.

## General recommendations

Please read these general recommended guidelines:

- Always be cautious, Forex is the largest and most liquid market in the world. It's the quickest way to lose your money.
- Don't rush, that's the quickest way to failure.
- Manage your expectations by setting realistic goals.
- Stay patient for opportunities matching strategy conditions.

## EA recommendations

Please read the following general recommendations related to running EA (Expert Advisor):

- Allow auto-position sizing to organically increase with account growth.
- Backtest EA using your broker's market data with variable spread.
- By default, EA is optimized to run on EURUSD symbol pair. Do not run on other pairs without optimization.
- Closely monitor account with spreads above 2 pip spreads or high volatility.
  Slow network or short disruptions may significantly impact the performance.
- Demo trade any new configuration for weeks before going live.
- Do not change random parameters or strategies without backtesting EA again.
- Do not increase any lot size or risk criteria if your tradings are going well.
- Do not run EA on laptop or PC which you need to shutdown every night.
  You need to run it on a VPS (Virtual Private Server) for reliable 24/7 operation.
- Invest time in understanding functionality before use.
  [[Test thoroughly|Home#testing]].
- It is not recommended to run different EAs on the same account. It can cause conflicts and problems.
- It is not recommended to run EA with the default parameters on symbol pairs with spread above 2 pips. You need to run optimization first.
- Rigorously backtest parameter changes prior to committing capital.
- Start small to evaluate performance holistically, then size wisely.
- When EA is losing constantly for weeks, check the settings. Consider running backtest and optimization against your broker's data.
- While running on live, keep monitoring your account (e.g. for any
  warnings/errors in the logs) if everything works as expected.

## Market recommendations

- Avoid trading during major news event.
- Beware spreads widening and high volatility during Forex news events.
- Stick to major and liquid symbols (e.g. EURUSD, EURGBP).

## Platform recommendations

- Do not switch between timeframes too often, it reloads EA each time for no reason (it's by platform design).
- Use MetaTrader 5 when possible over MetaTrader 4, it is more reliable. Especially for backtest and optimization.

## VPS

Best practises when running EA on VPS (Virtual Private Server):

- Choose hosting provider with reliable and fast VPSes.
- Disable automatic reboots of your operating system.
- Ensure a stable, high-quality internet connection with low latency to your broker's servers.
- Ensure platform and EA will start automatically when your system reboots.
- Periodically check your VPS whether platform and EA is still running as expected.
- You can also use dedicated server instead of VPS as well.
- Test different locations to see which one can produce lowest ping response.
- When using small instances on cloud providers, ensure they're fast enough.

----

Read next: [[IMPORTANT NOTES]]
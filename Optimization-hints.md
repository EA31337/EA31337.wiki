The optimization of the EA is a very challenging task. Here are few tips:

### Make all trades equal

All trades along the test should be equal as possible, so they're not dependent on the previous success or rely on the current balance, so:

- Set `LotSize` to the minimum (e.g. `0.01`), so they are not automatically increased with the balance.
- Use *Close time* to close trades after 24h, so profits from orders opened after a day or few are not taken into the account.

    If the trades are open for too long, that means something isn't right. Secondly, the conditions (based on technical indicator data) which were used to open the trades, after a day, they cannot be trusted anymore (support, resistance and pivot points are different each day). Otherwise, you're relying on success which were barely luck and won't repeat anymore.

### Make it simple

- Always test one strategy at a time. Then merge them at the final test.
- Avoid enabling any unnecessary params which can affects other params.

### Use large datasets

- When optimizing params, always test on the large dataset giving your trades as much as possible scenarios and different market conditions. For that reason, it's good to set fixed and minimum lot size (0.01).

### Troubleshooting

- If you're using too many filters and not many trades are opened (e.g. less than <100 trades), that's a bad sign, as you don't have enough dataset to optimize other params (in other words, the optimization results could be not reliable).
- For very slow optimization tests, use _Control points_ (not recommended) to have some rough idea which value is better, but the results cannot be reliable.
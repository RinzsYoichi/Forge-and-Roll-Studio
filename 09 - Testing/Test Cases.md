# Test Cases
## Foundation
- [ ] New player receives default data.
- [ ] Returning player loads saved data.
- [ ] Leaving saves data.
- [ ] Simulated save failure preserves prior data.

## Crate / Forge / Roll
- [ ] Out-of-range requests rejected.
- [ ] Forge success increases only that crate's Luck.
- [ ] Forge failure destroys crate and gives no reward.
- [ ] One crate cannot be rolled twice.
- [ ] Disconnect during reveal cannot duplicate or reroll.

## Guard / Safe Zone
- [ ] Guard hit drops the correct unbanked slime.
- [ ] Two players cannot claim the same drop.
- [ ] Safe Zone banks exactly once.
- [ ] Unclaimed drop returns to owner's pending rewards.

## Economy / Plot
- [ ] Plot assigned to one player only.
- [ ] Slime CPS calculated correctly.
- [ ] Purchases reject insufficient Coins.
- [ ] Favorite/locked slimes cannot auto-sell.
- [ ] Offline reward respects 4-hour cap and is granted once.

## Mobile / Performance
- [ ] UI fits small screen.
- [ ] Touch targets work.
- [ ] Performance acceptable with multiple players and slimes.

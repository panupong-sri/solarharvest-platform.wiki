*How the optimizer picks a recommended battery size, and what chemistry actually changes.*

## Chemistry comparison

| Chemistry | Depth of discharge | Round-trip efficiency | Cycle life | Notes |
| --- | --- | --- | --- | --- |
| LFP (LiFePO4) | 90% | 96% | \~4000 cycles | Best cycle life, tolerates partial state-of-charge — the default choice for daily solar cycling |
| NMC (Lithium) | 80% | 94% | \~2000 cycles | Higher energy density, more common in EV-derived storage |
| Lead-acid (VRLA) | 50% | 80% | \~500 cycles | Lowest upfront cost, heaviest, shortest life, low usable DoD |

## Dispatch simulation

For each candidate battery size, the optimizer runs an hour-by-hour dispatch: excess solar charges the battery (up to its C-rate and usable capacity), a deficit discharges it, and whatever’s left over exports to (or imports from) the grid. Sizes are tested from 0 up to your maximum in 0.5 kWh steps.

## Finding the recommended size

The sweep plots self-sufficiency and annual saving against battery size — both curves rise steeply at first, then flatten as the battery starts sitting full/empty more often. The optimizer recommends the “knee” of that curve: the largest size where each additional kWh still buys at least 1 percentage point of extra self-sufficiency. Beyond that point you’re paying for capacity that mostly goes unused.

[![Fig. — The optimizer's sweep and where the knee lands](images/BatterySweepFigure.png)](https://solarharvest-platform.vercel.app/wiki#w-battery-sizing)

Runs the app's own runBatteryOptimizer() on a mock year (6 kWp PV, 22 kWh/day residential load, <span>$</span>300/kWh, <span>$</span>0.25 buy / <span>$</span>0.05 feed-in). Top: self-sufficiency climbs steeply, then flattens. Middle: the extra self-sufficiency each kWh buys; the knee is the last size before that drops under 1 pp/kWh. Bottom: over three spring days the knee-sized battery cycles fully, while a battery twice as big never empties — capacity you pay for but rarely use. Lead-acid's 50% DoD pushes the knee to a much larger nameplate. This mock year has day-to-day weather; the Battery tab repeats one average day per month, so its results look smoother.

[Try it live →](https://solarharvest-platform.vercel.app/wiki#w-battery-sizing)

> [!NOTE]
> See [LCOE vs LCOS](#w-lcoe) for how the battery’s own levelized cost is computed, and how it should be compared against the buy/sell tariff spread rather than against LCOE directly.

> [!WARNING]
> The year is built from twelve average days, one per month, repeated. Seasons are included, but runs of cloudy or very sunny days are not. Real self-sufficiency is usually somewhat lower than shown. Battery ageing is not modelled either.

*Matching solar generation against your own demand, hour by hour.*

Self-consumption analysis compares your hourly generation shape against your hourly load shape — not just annual totals — because a kWh generated at noon and a kWh generated at 7pm are worth very different amounts if you can’t export or store the difference.

## Self-consumption ratio (SC%)

```math
SC\% = \frac{\text{energy used directly on-site}}{\text{total generation}} \times 100
```

Driven mainly by how well your load shape overlaps the solar curve. A daytime-heavy load (office, factory) self-consumes far more than a residential evening-peaked one, at the same system size.

## Self-sufficiency ratio (SS%)

```math
SS\% = \frac{\text{energy used directly on-site}}{\text{total load}} \times 100
```

The flip side — what share of your total consumption is met by solar rather than grid import. SS% falls as system size grows relative to load (each extra kWp increasingly gets exported rather than displacing more import), while SC% falls as load grows relative to system size.

[![Fig. — One day of generation vs load](images/SelfConsumptionFigure.png)](https://solarharvest-platform.vercel.app/wiki#w-self-consumption)

Load shapes are the Load tab's own presets, scaled to the daily total. The green area is counted in both ratios; the orange wash is exported at feed-in tariff, the red wash is bought from the grid. Hour by hour, self-consumption is min(generation, load) — exactly what computeSelfConsumption() sums. The lower chart sweeps PV size for this load: SS% saturates while SC% keeps falling.

[Try it live →](https://solarharvest-platform.vercel.app/wiki#w-self-consumption)

> [!TIP]
> Oversizing a system without storage or demand-shifting quickly hits diminishing returns: SC% drops sharply once generation exceeds midday load, because the surplus can only be exported at the (usually much lower) feed-in tariff.

## Energy balance

The four flows — generation, self-consumed, exported, and grid-imported — always balance: generation = self-consumed + exported, and load = self-consumed + grid import. The Financial tab’s Energy Balance card shows this split without a battery, using the average day of each month. Real days vary more, so actual self-consumption is usually a little lower.

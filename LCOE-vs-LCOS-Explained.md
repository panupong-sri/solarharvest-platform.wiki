*What generation actually costs per kWh — and why storage needs its own version of the same idea.*

## Levelized cost of energy (LCOE)

The lifetime average cost of generating one kWh from your PV system:

```math
LCOE = \frac{C_0 + \sum_{n=1}^{N} \frac{C_{O\&M,n}}{(1+r)^n}}{\sum_{n=1}^{N} \frac{E_n}{(1+r)^n}}
```

- $`C_0`$: upfront cost, after any subsidy
- $`C_{O\&M,n}`$: O&M cost in year n. The app raises it by 2.5% every year
- $`E_n`$: annual energy generated in year n, accounting for degradation
- $`r`$: discount rate — the time value of money
- $`N`$: project lifetime (years, typically 25)

[![Fig. — What discounting does to the kWh in the denominator](images/LcoeFigure.png)](https://solarharvest-platform.vercel.app/wiki#w-lcoe)

Demo: 10 kWp, 14,500 kWh in year 1, 0.5%/yr degradation, $15/kWp/yr O&M rising 2.5% a year. Grey bars are the energy actually produced; blue bars are the same kWh after dividing by (1+r)^n. Because the capital cost is all paid on day one while the energy trickles in over 25 years, a higher discount rate shrinks the denominator and raises LCOE — the same system gets more expensive per kWh when money is expensive.

[Try it live →](https://solarharvest-platform.vercel.app/wiki#w-lcoe)

> [!TIP]
> LCOE below the prevailing grid tariff means solar is cheaper than buying from the utility — but only for the kWh you use yourself. Exported energy earns the feed-in tariff instead. To see how sunlight, build cost and financing move LCOE around the world, open the [Atlas maps](https://solarharvest-platform.vercel.app/#world).

## Levelized cost of storage (LCOS)

LCOS answers the same question for a battery: what does it cost, per kWh cycled through the battery over its life, to store and discharge energy? SolarHarvest’s battery optimizer computes it as:

```math
LCOS = \frac{C_\text{battery}}{\text{DoD} \times \text{cycle life}}
```

*An LFP battery at <span>$</span>200/kWh, 90% DoD and 4000 cycles: LCOS ≈ <span>$</span>0.056/kWh. Efficiency losses and the cost of charging are left out.*

[![Fig. — LCOS by chemistry vs the tariff spread it must beat](images/LcosFigure.png)](https://solarharvest-platform.vercel.app/wiki#w-lcoe)

LCOS = price ÷ (DoD × cycle life), the same formula the Battery tab uses. Storing a kWh instead of exporting it earns the buy price minus the feed-in tariff; a chemistry whose bar ends right of the red line loses money on every cycle. Same $/kWh price applied to all three so the difference is purely DoD × cycle life.

[Try it live →](https://solarharvest-platform.vercel.app/wiki#w-lcoe)

> [!WARNING]
> LCOE and LCOS are not interchangeable — mixing them up leads to bad decisions. LCOE is the cost of the electron the moment it’s generated; LCOS is the extra cost of moving that electron in time. A battery is only worth adding when the value of shifting consumption (LCOS) is less than the tariff spread it’s arbitraging.

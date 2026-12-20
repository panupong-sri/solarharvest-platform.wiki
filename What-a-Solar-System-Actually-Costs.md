*CAPEX is the sticker price, OPEX is what you keep paying — a realistic design accounts for both.*

Capital expenditure (CAPEX) is the total upfront investment to procure, install, and commission a PV system — the C₀ term in every financial metric above. It is the single most important input to any PV financial model, and it’s also the easiest number to get wrong with a single blended $/W figure.

```math
C_0 = \left(\sum_{i} r_i \cdot W_p\right) \times \left(1 + \frac{\%_\text{EPC}}{100}\right) \times \left(1 + \frac{\%_\text{cont}}{100}\right)
```

*ri — unit cost of line item i ($/Wp); Wp — installed DC peak power; %EPC — engineering & commissioning fee; %cont — contingency reserve.*

## Why line items differ by system type

Rooftop, ground-mount, and floating (FPV) systems need genuinely different physical plant — floating solar in particular replaces racking with pontoons and mooring, and adds marine cabling and shore landing costs that a rooftop system never sees.

## Starting values in the estimator

| Item, $/Wp or % of subtotal | Rooftop | Ground | Floating |
| --- | --- | --- | --- |
| PV modules | $0.21–0.32 | $0.18–0.28 | $0.20–0.30 |
| Inverters | $0.07–0.12 | $0.05–0.09 | $0.06–0.11 |
| Racking | $0.05–0.08 | $0.06–0.10 | — |
| Floating platform | — | — | $0.13–0.25 |
| Anchoring and mooring | — | — | $0.05–0.09 |
| Installation and labour | $0.10–0.25 | $0.06–0.14 | $0.10–0.22 |
| Engineering and commissioning | 7–10% | 7–10% | 8–12% |
| Contingency | 5% | 5% | 5–8% |
| Build cost, $/Wp | $0.53–0.97 | $0.52–0.95 | $0.76–1.45 |
| Running cost, $/kWp a year | $7.0–13.0 | $5.8–12.3 | $8.4–16.3 |

Each range runs across the three project scales, and larger projects usually cost less per watt. Some items, such as cables and grid connection, are left out of the table but included in the totals.

[![Fig. — CAPEX build-up by system type ($/Wp)](images/CapexFigure.png)](https://solarharvest-platform.vercel.app/wiki#w-capex-est)

Scale tiers: rooftop \< 50 kWp / 50–500 kWp / \> 500 kWp; ground \< 1 MWp / 1–10 MWp / \> 10 MWp; floating \< 1 MWp / 1–10 MWp / \> 10 MWp. Computed with the app's capexPresetRates() + capexCalc() presets, grouped into six buckets (hover a segment for its line items). Floating swaps racking for pontoons and mooring and adds marine cabling, which is why its structure and electrical segments are the largest. EPC and contingency are percentages, so they scale with everything to their left.

[Try it live →](https://solarharvest-platform.vercel.app/wiki#w-capex-est)

> [!TIP]
> These are our own estimates, not quotes or published benchmarks, so replace them with local prices. The estimator shows ±30% around the build cost and ±25% around the running cost. Use it for early screening only.

## OPEX doesn’t stop after commissioning

Yearly operation and maintenance covers inspection, cleaning, inverter service, insurance, monitoring and a reserve for replacing inverters. Ground and floating systems add items such as land lease, vegetation or anchor checks. The estimator has 11 kinds of item in all, and the total feeds every LCOE and NPV calculation.

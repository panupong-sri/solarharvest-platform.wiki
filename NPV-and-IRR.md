*The two standard measures of investment attractiveness.*

## Net present value (NPV)

```math
NPV = -C_0 + \sum_{n=1}^{N} \frac{CF_n}{(1+r)^n}
```

- $`CF_n`$: net cash flow in year n: revenue minus O&M
- $`r`$: discount rate
- $`C_0`$: initial investment, after any subsidy

**Decision rule:** NPV \> 0 → project creates value. NPV \< 0 → destroys value. NPV = 0 → exactly breaks even at the discount rate.

## What changes from year to year

| Item | In the model |
| --- | --- |
| Output | Falls by your degradation rate, 0.5% a year to start |
| Electricity tariff | Rises by your escalation rate, 2% a year to start |
| Feed-in tariff | Stays the same every year |
| O&M cost | Rises 2.5% a year |
| Tax and loans | Not included |

All output earns the electricity tariff unless you turn on “Model self-consumption”. Then your own use earns the tariff, and the rest earns the feed-in rate.

## Internal rate of return (IRR)

IRR is the discount rate that makes NPV exactly zero:

```math
0 = -C_0 + \sum_{n=1}^{N} \frac{CF_n}{(1+IRR)^n}
```

*Solved numerically (Newton-Raphson) — there's no closed form.*

[![Fig. — NPV as a function of discount rate; IRR is where it hits zero](images/NpvIrrFigure.png)](https://solarharvest-platform.vercel.app/wiki#w-npv)

Every point re-runs calculateFinancial() for the demo 10 kWp system with a different discount rate. At r = 0 NPV is just the sum of all cash flows; as r rises, distant revenue counts for less and the curve falls. The crossing is the IRR — the highest cost of capital the project can bear and still break even. Raise the cost or cut the tariff and watch the crossing slide left.

[Try it live →](https://solarharvest-platform.vercel.app/wiki#w-npv)

> [!NOTE]
> Compare IRR with your discount rate: the return you could earn elsewhere, or your cost of borrowing. The project is worthwhile when IRR is higher. If the cash flow never recovers the cost, there may be no meaningful IRR.

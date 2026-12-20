*The simplest financial metric — and its two flavors.*

## Simple payback

The number of years of undiscounted net cash flow it takes to recover the initial investment — add up net revenue year by year until it crosses zero. The app counts part of the last year too, so you may see 7.4 years rather than 8. This is the payback shown on the Financial tab.

## Discounted payback

The same idea, but each year’s cash flow is first discounted to present value — always longer than simple payback. The app doesn’t show it, but the figure below compares the two.

[![Fig. — Cumulative cash flow: simple vs discounted payback](images/PaybackFigure.png)](https://solarharvest-platform.vercel.app/wiki#w-payback)

Both lines start at −C₀ and climb with each year's net cash flow (the same rows as the Financial tab's cash-flow table). The discounted line climbs more slowly, so it crosses zero later — and its end point is exactly the NPV. Everything right of the crossing is what payback ignores.

[Try it live →](https://solarharvest-platform.vercel.app/wiki#w-payback)

> [!WARNING]
> Payback period ignores everything that happens after the crossover point — a system with a 6-year payback and a 15-year useful life is not automatically better than one with an 8-year payback and a 30-year life. Use NPV or IRR to compare projects of different lifetimes fairly; payback is best read as a liquidity/risk check, not a profitability ranking.

## Cash flow table

The Financial tab’s year-by-year table shows, for each year: degraded generation, the electricity tariff (after escalation), revenue, O&M cost, net cash flow, and cumulative cash flow — the same numbers the cumulative cashflow chart plots, in raw form for export.

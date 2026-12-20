*Where the weather and irradiance data actually comes from.*

## PVGIS

The Simple Cal tab calls the European Commission’s [PVGIS](https://re.jrc.ec.europa.eu/pvg_tools/en/) API, a free service from the European Commission. You choose 1 to 5 years of real weather, ending in 2022, and PVGIS returns the output for every hour. Finding the optimal tilt and azimuth is a separate request, sent only when you click that button. Coverage is wide but not global, so a site outside it returns an error.

## TMY — Typical Meteorological Year

The Advanced Cal tab instead pulls a Typical Meteorological Year — a synthetic year built by selecting the most statistically representative month from each of several years of historical data, so extreme years don’t skew the estimate. It says what a normal year looks like, not how much years differ.

## Getting the timing right

PVGIS labels every row of the typical year on the hour, but its sunlight values belong to a moment a little later: half an hour later for ERA5 weather, about ten minutes for SARAH. The app moves each row to its true time. It also recalculates direct sunlight from the total and diffuse values, because the original can show impossible peaks at sunrise. Monthly totals use the site’s local time.

## Accuracy & uncertainty

Sunlight estimated from satellites and weather models differs from a ground measurement by several percent, mostly because of clouds. Weather also changes from year to year. That second part is what P50, P75 and P90 describe: the yearly energy expected to be reached in 50%, 75% or 90% of years.

The app ranks the years you chose, so P90 needs at least 2 years and is rough with 5 or fewer. Lenders normally ask for a longer record.

[![Fig. — P50 vs P90 from year-to-year variability](images/P50P90Figure.png)](https://solarharvest-platform.vercel.app/wiki#w-data-sources)

Annual yield modeled as a normal distribution around P50. P90 sits 1.28σ below the median, so doubling the uncertainty doubles the haircut lenders apply. Dots are example historical years drawn from the same distribution — roughly 1 in 10 lands left of the P90 line. The app itself ranks at most 5 real years, so its P90 is a rougher figure than this smooth curve suggests. Hover to read the exceedance probability.

[Try it live →](https://solarharvest-platform.vercel.app/wiki#w-data-sources)

> [!NOTE]
> The Atlas uses a newer PVGIS version and lists all its sources, terms and assumptions in its [Sources chapter](https://solarharvest-platform.vercel.app/#sources).

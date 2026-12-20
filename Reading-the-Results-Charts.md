*How much, when, and where the energy goes.*

## When is it produced?

**Average daily curve.** The line is the average output at each hour, in the site’s local time. The shaded band runs from P10 to P90 of the days: output was inside it on 8 days out of 10. Over a whole year the band mixes weather with seasons. Pick one month to see mostly weather.

**Hourly generation, every day.** Each column is a day and each row is an hour, so the whole year fits in one picture. Pale vertical stripes are cloudy days. The curved edges show sunrise and sunset moving with the seasons. Click a day to see its curve.

> [!NOTE]
> On Simple Cal, averages use all the years you chose, while the band and the daily view use only the latest one. On Advanced Cal, everything comes from one typical year.

## Where does the energy go? (Advanced Cal only)

**Energy losses.** The chart starts from what the panels would make at their rated efficiency, then removes one loss at a time. What remains is the performance ratio.

| Step | Cause |
| --- | --- |
| Reflection | Light bounces off the glass at low sun angles. Not modelled for dual-axis trackers |
| Low light | Efficiency changes slightly in weak sun. This can also be a small gain |
| Heat | Cells above 25 °C lose voltage. In cold places this can be a gain |
| Inverter conversion | Energy used turning DC into AC |
| Inverter clipping | Output above the inverter's limit |
| Row shading | Fixed rows only, in Polygon mode. For trackers it is already left out of the ideal output |

**Output duration curve.** All 8,760 hours sorted from highest to lowest. A flat top means the inverters are at their limit, and the shaded part above it is clipped energy. Where the curve meets zero tells you how many hours a year the system produces anything.

> [!TIP]
> If the top is flat for hundreds of hours, try a lower [DC/AC ratio](https://github.com/panupong-sri/solarharvest-platform/wiki/DC%E2%80%90AC-Ratio-and-Clipping). If output never comes near the limit, the inverter may be larger than you need.

Losses from dirt, wiring and mismatch never appear here, because Advanced Cal doesn’t simulate them.

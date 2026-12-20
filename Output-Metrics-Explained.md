*What the stat tiles on the results actually mean.*

| Metric | Meaning | Shown on |
| --- | --- | --- |
| Annual generation | AC energy expected in an average year, after the losses in the model | Both |
| Daily average | Annual generation ÷ 365 | Both |
| Specific yield | kWh per kWp installed. Compares sites and designs of different sizes | Both |
| Irradiation | Sunlight reaching each m² of panel in a year. It is not the sunlight on flat ground | Both |
| Energy density | kWh per m² of panel surface. The area is estimated from peak power and a typical efficiency for the technology, and leaves out row gaps | Simple Cal |
| Performance ratio (PR) | Annual generation ÷ (irradiation × peak power). The gap to 100% is the losses. 75–85% is common | Both |
| Fill factor | A typical value for the technology, shown for reference. It isn't calculated from your design and doesn't affect the yield | Simple Cal |
| CO₂ offset | Generation × 475 g of CO₂ per kWh, a world average. Your grid may be higher or lower | Simple Cal |
| Capacity factor | Generation ÷ (kWp × 8,760 h). Roughly 10–25% is normal for solar | Simple Cal |
| Peak power | The highest hourly AC output in the typical year | Advanced Cal |
| DC capacity | Rated power of the panels in your string design. It can differ slightly from the target size | Advanced Cal |
| Row shading loss | Energy lost because rows shade each other. Already subtracted from the yield | Both, Polygon mode |

On Advanced Cal, the performance ratio is the last bar of the energy losses chart.

[![Fig. — Where the performance ratio goes](images/LossWaterfallFigure.png)](https://solarharvest-platform.vercel.app/wiki#w-output-metrics)

Illustrative numbers, not your design. Red bars are the losses the Advanced Cal tab simulates, in the order of its own loss chart. Grey bars are real losses it leaves out, so a built system delivers less than Advanced Cal shows. Each loss applies to what the one before it left. On 1 kWp, 1 kWh/m² of sunlight ideally gives 1 kWh, so specific yield is irradiation × performance ratio.

[Try it live →](https://solarharvest-platform.vercel.app/wiki#w-output-metrics)

> [!NOTE]
> Specific yield and performance ratio are the two most useful metrics for comparing designs at the same site, because system size doesn’t affect them.

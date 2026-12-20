*Why rows can't be packed arbitrarily close — the geometry behind the row pitch in Polygon mode.*

Tilted panel rows cast shadows on the row behind them. Pack rows too tightly and the front of each row shades the next one when the sun is low. Row pitch is the distance from one row to the same point on the next. No practical pitch removes shading completely, because shadows become endless at sunrise and sunset. The question is how much to accept.

```math
\text{pitch} = h\cos\theta + \frac{h\sin\theta}{\tan\gamma}
```

*h — panel height along the slope; θ — tilt angle; γ — sun angle that must stay clear, measured in the cross-section of the rows.*

- $`\gamma`$: the lowest sun angle between 9:00 and 15:00 solar time over the year, usually at 9:00 on the winter solstice, with a floor of 5° at high latitudes. Using the noon sun instead leaves rows shading each other every winter morning and afternoon

[![Fig. — Shade-free 9:00–15:00 row pitch, drawn to scale](images/RowSpacingFigure.png)](https://solarharvest-platform.vercel.app/wiki#w-row-spacing)

Computed with the same shadeFreePitch() the row pitch optimizer uses for its “Shade-free 9–15 h” goal. The ray grazes the top edge of the front row and lands exactly at the foot of the next row — any tighter and the back row starts losing its bottom cells inside the 9:00–15:00 window. Outside it, a little shading remains. The lower chart shows why high-latitude sites need so much more land.

[Try it live →](https://solarharvest-platform.vercel.app/wiki#w-row-spacing)

## Choosing a pitch

| Optimizer goal | What it finds | Good for |
| --- | --- | --- |
| Shading limit | The tightest pitch that keeps annual shading loss under your limit (1% to start) | Most projects |
| Shade-free 9–15 h | The tightest pitch with no shading from 9:00 to 15:00 solar time | Design briefs that ask for a shade-free window |
| Most site energy | The pitch with the highest energy per m² of ground, even if each panel yields less | Small sites where panels are cheap |

The search is called “Find optimal row pitch”. In Polygon mode it sits in the layout settings under the map. In Single point mode it is under “Adjust assumptions” with the area required. Nothing changes until you click Apply, and only Polygon mode subtracts row shading from the yield.

A thin shadow costs more than its area. It switches off a whole bypass-diode section: one half of a half-cut portrait panel, or one third of a landscape panel. Single-axis trackers are assumed to backtrack, so they lose only the light they turn away from. See [Trackers & Backtracking](https://github.com/panupong-sri/solarharvest-platform/wiki/Trackers-and-Backtracking).

The optimizer uses a clear-sky year, so it responds instantly. The yield calculation applies the same geometry to real hourly weather and usually shows a lower loss, because clouds hide the sun. The gap is small in sunny climates and can reach about half in cloudy, high-latitude ones. Both count direct light only and treat every row as a long row with another in front, so small arrays lose less than shown. E-W pairs and dual-axis trackers are not covered.

## Edge setback

A clearance strip kept clear around the site boundary for access roads, fencing, and maintenance — subtracted from the usable area before panels are placed.

## Utilization

The share of available panel positions actually used, called Utilization in the app. It starts at 85%, which leaves 15% free for walkways, inverters and other equipment.

> [!TIP]
> Leave at least about 0.5 m of clear space between rows for cleaning and maintenance, even if shading allows less.

*Two ways into the same design, depending on what you already know.*

|  | Polygon | Single point |
| --- | --- | --- |
| You know | The roof or field | The system size |
| You do | Trace the outline on the map | Pick one location and enter kWp |
| You learn | How many panels and kWp fit | How much area the system needs |
| Row shading | Included in the yield | Not included |
| Layout drawing and 3D view | Yes | No |

## From land to capacity

In Polygon mode the layout appears right under the map. The app places real-size panels in rows inside your outline, leaves out the edge setback, then keeps only the share set by Utilization. The rest is left for walkways, inverters and other equipment.

The capacity that fits is a suggestion. Your system size changes only when you click the “Use … kWp” button, so you can also plan for less than the site could hold.

## From capacity to land

In Single point mode the results show the area required. This runs the same layout rules backwards: panels needed, divided by Utilization, times the ground each one takes up at your row pitch, plus the setback. It assumes a square site, so a long or irregular one needs more.

> [!NOTE]
> Both directions start from 400 W panels, a 3.5 m row pitch, a 1 m setback and 85% utilization. Picking a module on the Advanced Cal tab updates the panel power and scales its size to match. See [Row Spacing & Shading](https://github.com/panupong-sri/solarharvest-platform/wiki/Row-Spacing-and-Shading) for choosing the pitch.

The panel count is a planning estimate. It doesn’t know about trees, chimneys, slopes or what the roof can carry.

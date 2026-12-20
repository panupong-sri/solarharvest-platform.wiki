*Why more panel power than inverter power is usually a good idea.*

```math
\text{DC/AC} = \frac{\text{panel power (kWp)}}{\text{inverter AC power (kW)}}
```

Panels rarely reach their rated power, because they run warm and the sun is seldom straight on. A slightly smaller inverter is therefore busy for more hours. If the panels do offer more than it can pass on, the extra is lost. That is clipping.

| Ratio | What the String Designer says |
| --- | --- |
| Below 0.8 | Undersized: the inverter is larger than the panels need |
| 0.8 to 1.3 | Good |
| 1.3 to 1.5 | Moderate clipping |
| Above 1.5 | Heavy clipping: use fewer strings or a lower ratio |

[![Fig. — One clear day at different DC/AC ratios](images/ClippingFigure.png)](https://solarharvest-platform.vercel.app/wiki#w-dc-ac)

Clear equinox day at 15° N, open rack, with conversion losses left out. Output is per kilowatt of inverter. Panels seldom reach their rated power because they run warm, so a ratio slightly above 1 clips little or nothing. Adding more panels widens the day's shoulders while the top is cut off. A clear day is the worst case: over a whole year, with clouds, the clipped share is smaller.

[Try it live →](https://solarharvest-platform.vercel.app/wiki#w-dc-ac)

For your own design, run the simulation and look at the output duration curve. It shows how many hours a year the inverters sit at their limit and how much energy is clipped. See [Reading the Results Charts](https://github.com/panupong-sri/solarharvest-platform/wiki/Reading-the-Results-Charts).

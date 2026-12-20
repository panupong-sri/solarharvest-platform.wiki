*What the 3D electrical view on the Advanced Cal tab shows, and how the inverter picks its working point.*

## From one module to the whole system

| Level | What adds up | What stays the same |
| --- | --- | --- |
| Modules in series → string | Voltage | Current |
| Strings in parallel → inverter input | Current | Voltage |
| Inverters in parallel → system | AC current and power | AC voltage |

The System hierarchy in the String Designer shows the ratings at each level. With a traced polygon, the 3D view in the Advanced Cal results also draws the wiring and a live curve for one inverter. Press Play to watch it through the day.

## The load line

At each moment the panels can work anywhere on their I-V curve. The inverter chooses the point by acting like a resistance, R = V / I. On the chart that is a straight line with slope 1/R, and the system works where it crosses the curve.

| State | What is happening |
| --- | --- |
| MPPT | The inverter holds the point of maximum power |
| Edge of MPPT window | The best voltage is outside the inverter's range, so it stays at the edge and loses some power |
| Clipping | The panels offer more than the rated input, so the inverter moves to a higher voltage where they give less |
| Off | Too little light, or too little voltage, to start |

[![Fig. — Where the inverter sits on the curve](images/OperatingPointFigure.png)](https://solarharvest-platform.vercel.app/wiki#w-live-iv)

Runs the same code as the live curve on the Advanced Cal tab, with a 410 Wp module and a 40 kW inverter from the CEC list. Try 12 strings in full sun to see clipping: the point slides right, away from the peak. Then shorten the strings to 9 and the peak falls below the 390 V window, so the inverter waits at its edge. These settings ignore the string checks on purpose, to show what each limit does.

[Try it live →](https://solarharvest-platform.vercel.app/wiki#w-live-iv)

> [!NOTE]
> The live view assumes a clear sky, 25 °C air, light wind, and no row shading or cable losses. With floating panels the air is cooler by your cooling offset. It explains one moment and won’t match the yearly yield, which uses real weather. For the equation behind the curve, see [What’s a Single-Diode Model?](https://github.com/panupong-sri/solarharvest-platform/wiki/What-is-a-Single%E2%80%90Diode-Model)

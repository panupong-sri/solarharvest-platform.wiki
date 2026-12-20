*The design workflow, and what each tab is for.*

SolarHarvest is organized as a left-to-right design workflow — each tab builds on the ones before it. You don’t have to use every tab; the Simple Cal tab alone gives a full annual generation estimate from just a location and a system size. Every input and result has an (i) icon with a short definition, and this wiki explains the ideas behind them.

## Suggested order

1. **Atlas** — the starting page. Compare places, layouts and types of plant to get a feel for solar. It doesn’t use your design. See [Inside the Solar Atlas](https://github.com/panupong-sri/solarharvest-platform/wiki/Inside-the-Solar-Atlas).
2. **Simple Cal** — if you know your land, trace a polygon to see how much capacity fits. If you know your system size, choose a single point and see the area it needs. Set tilt/azimuth/tracking, then get an annual kWh estimate from PVGIS. See [Start from Land or from Size](https://github.com/panupong-sri/solarharvest-platform/wiki/Start-from-Land-or-from-Size).
3. **Advanced Cal** — swap in a real module + inverter from the CEC database (or fit your own from a datasheet). The app suggests matching equipment, checks the [string voltages](https://github.com/panupong-sri/solarharvest-platform/wiki/String-Design-and-Voltage-Limits), then simulates every hour of a typical year and shows where energy is lost.
4. **Load** — build an hourly electricity consumption shape, either from a preset, time blocks, or hour-by-hour entry.
5. **Battery** — size a battery against your generation and load shapes; the app tries many sizes and recommends the point where extra capacity stops paying its way.
6. **Financial** — turn any of the above into NPV, IRR, payback, and LCOE, with editable CAPEX/OPEX estimators.

[![Fig. — How the steps feed each other](images/WorkflowDiagram.png)](https://solarharvest-platform.vercel.app/wiki#w-how-to-use)

Arrows show the usual route. The site you choose is shared by Simple Cal and Advanced Cal, but each tab keeps its own tilt, mounting and size. Battery and Financial can use the result of either one. The Solar Atlas stands apart: it has its own data and doesn't use your design.

[Try it live →](https://solarharvest-platform.vercel.app/wiki#w-how-to-use)

| Tab | Input | Output |
| --- | --- | --- |
| Atlas | A place, solar type and angle | Maps and charts for comparing |
| Simple Cal | Point or polygon, tilt/azimuth, kWp | Annual kWh, P50/P90, every hour of a year, panel layout or land required |
| Advanced Cal | Real module + inverter, string design | Simulated kWh, loss chart, clipping, wiring and live I-V curve |
| Load | Consumption shape | 24h load profile |
| Battery | Chemistry, cost, sizing bounds | Recommended kWh, payback, LCOS |
| Financial | CAPEX/OPEX, tariffs | NPV, IRR, LCOE, payback |

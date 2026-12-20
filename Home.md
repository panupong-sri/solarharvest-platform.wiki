[SolarHarvest](https://solarharvest-platform.vercel.app) shows where solar power is cheap, estimates what a roof or solar farm would produce, designs it with real modules and inverters, and works out its battery and returns. This wiki explains the data, physics and economics behind each number.

It is the same text as the [wiki in the app](https://solarharvest-platform.vercel.app/wiki), where the figures are interactive. To run or change the platform, see the [README](https://github.com/panupong-sri/solarharvest-platform#readme).

## Contents

**Getting Started**

- [How to Use This Tool](https://github.com/panupong-sri/solarharvest-platform/wiki/How-to-Use-This-Tool): The design workflow, and what each tab is for.
- [Start from Land or from Size](https://github.com/panupong-sri/solarharvest-platform/wiki/Start-from-Land-or-from-Size): Two ways into the same design, depending on what you already know.
- [System Types](https://github.com/panupong-sri/solarharvest-platform/wiki/System-Types): Solar Farm, Rooftop, and Floating (FPV) each change how the system actually behaves.

**Data Sources**

- [Data Sources: PVGIS & TMY](https://github.com/panupong-sri/solarharvest-platform/wiki/Data-Sources-PVGIS-and-TMY): Where the weather and irradiance data actually comes from.

**Physics**

- [Panel Efficiency & Temperature](https://github.com/panupong-sri/solarharvest-platform/wiki/Panel-Efficiency-and-Temperature): How temperature reduces PV output, and how different technologies compare.
- [What's a Single-Diode Model?](https://github.com/panupong-sri/solarharvest-platform/wiki/What-is-a-Single%E2%80%90Diode-Model): The equation that turns sunlight, temperature, and a module datasheet into an actual I-V curve.
- [Simple Cal vs Advanced Cal: Why They Differ](https://github.com/panupong-sri/solarharvest-platform/wiki/Simple-Cal-vs-Advanced-Cal-Why-They-Differ): Two honest answers to slightly different questions.
- [Terrain Horizon Shading](https://github.com/panupong-sri/solarharvest-platform/wiki/Terrain-Horizon-Shading): Why the same panel can yield less behind a mountain, even in full 'sunshine'.

**Layout & Geometry**

- [Row Spacing & Shading](https://github.com/panupong-sri/solarharvest-platform/wiki/Row-Spacing-and-Shading): Why rows can't be packed arbitrarily close — the geometry behind the row pitch in Polygon mode.
- [E-W Pair Layout](https://github.com/panupong-sri/solarharvest-platform/wiki/E%E2%80%90W-Pair-Layout): An alternative to south-facing rows for flat roofs and tight sites.
- [Trackers & Backtracking](https://github.com/panupong-sri/solarharvest-platform/wiki/Trackers-and-Backtracking): Following the sun gives more energy per panel, at the cost of space and money.
- [Coverage & Land Intensity](https://github.com/panupong-sri/solarharvest-platform/wiki/Coverage-and-Land-Intensity): How densely a site is actually packed with panels.

**Equipment**

- [String Design & Voltage Limits](https://github.com/panupong-sri/solarharvest-platform/wiki/String-Design-and-Voltage-Limits): Why cold mornings set the longest string and hot afternoons set the shortest.
- [DC/AC Ratio & Clipping](https://github.com/panupong-sri/solarharvest-platform/wiki/DC%E2%80%90AC-Ratio-and-Clipping): Why more panel power than inverter power is usually a good idea.
- [How Equipment Is Recommended](https://github.com/panupong-sri/solarharvest-platform/wiki/How-Equipment-Is-Recommended): What the app checks before it suggests a module or inverter.
- [Module to Grid: The Live I-V Curve](https://github.com/panupong-sri/solarharvest-platform/wiki/Module-to-Grid-The-Live-I%E2%80%90V-Curve): What the 3D electrical view on the Advanced Cal tab shows, and how the inverter picks its working point.

**Results**

- [Output Metrics Explained](https://github.com/panupong-sri/solarharvest-platform/wiki/Output-Metrics-Explained): What the stat tiles on the results actually mean.
- [Reading the Results Charts](https://github.com/panupong-sri/solarharvest-platform/wiki/Reading-the-Results-Charts): How much, when, and where the energy goes.

**Load & Storage**

- [Load Profiles & Self-Consumption](https://github.com/panupong-sri/solarharvest-platform/wiki/Load-Profiles-and-Self%E2%80%90Consumption): Matching solar generation against your own demand, hour by hour.
- [Battery Sizing & Chemistry](https://github.com/panupong-sri/solarharvest-platform/wiki/Battery-Sizing-and-Chemistry): How the optimizer picks a recommended battery size, and what chemistry actually changes.

**Financial**

- [LCOE vs LCOS, Explained](https://github.com/panupong-sri/solarharvest-platform/wiki/LCOE-vs-LCOS-Explained): What generation actually costs per kWh — and why storage needs its own version of the same idea.
- [NPV & IRR](https://github.com/panupong-sri/solarharvest-platform/wiki/NPV-and-IRR): The two standard measures of investment attractiveness.
- [Payback Period](https://github.com/panupong-sri/solarharvest-platform/wiki/Payback-Period): The simplest financial metric — and its two flavors.
- [What a Solar System Actually Costs](https://github.com/panupong-sri/solarharvest-platform/wiki/What-a-Solar-System-Actually-Costs): CAPEX is the sticker price, OPEX is what you keep paying — a realistic design accounts for both.

**Solar Atlas**

- [Inside the Solar Atlas](https://github.com/panupong-sri/solarharvest-platform/wiki/Inside-the-Solar-Atlas): A tour for comparing places and layouts, and how its numbers differ from your own design.

**Reference**

- [Glossary](https://github.com/panupong-sri/solarharvest-platform/wiki/Glossary): Quick reference for terms used throughout SolarHarvest.

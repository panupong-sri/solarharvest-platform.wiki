*Why cold mornings set the longest string and hot afternoons set the shortest.*

A string is a group of panels wired one after another. Their voltages add up while the current stays the same. The inverter accepts only a certain voltage range, so the number of panels per string has an upper and a lower limit.

## The upper limit: cold

Panel voltage rises as cells get colder. The highest voltage comes on a cold, bright morning before the inverter starts, when the string sits at its open-circuit voltage.

```math
V_\text{oc,cold} = V_\text{oc} + \beta_\text{oc}\,(T_\text{min} - 25) \qquad N_\text{max} = \left\lfloor \frac{V_\text{limit}}{V_\text{oc,cold}} \right\rfloor
```

*βoc is negative, in volts per °C. Tmin is the design minimum temperature you enter.*

## The lower limit: heat

Voltage falls as cells warm. If the string’s working voltage (Vmp) drops below the bottom of the inverter’s MPPT window, the inverter can’t hold the panels at their best point. The app requires Vmp at 25 °C to sit inside the window, and recommendations are also checked at a 70 °C cell.

[![Fig. — How many modules fit on one string](images/StringVoltageFigure.png)](https://solarharvest-platform.vercel.app/wiki#w-string-design)

Uses the String Designer's own formulas with a 410 Wp module and a 40 kW inverter from the CEC list. Each bar runs from the string's lowest working voltage (Vmp at a 70 °C cell) up to its highest possible voltage (Voc on the coldest morning). The green band is the inverter's MPPT window, 390–850 V. A colder site lifts the top of every bar, so the longest safe string gets shorter.

[Try it live →](https://solarharvest-platform.vercel.app/wiki#w-string-design)

> [!WARNING]
> The CEC list has no maximum input voltage or current. For CEC inverters the app uses the top of the MPPT window as a cautious voltage limit, and shows the rated current for information only. Check both on the datasheet before you build. If you enter a custom inverter, its own limits are used.

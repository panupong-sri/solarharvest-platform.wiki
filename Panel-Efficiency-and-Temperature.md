*How temperature reduces PV output, and how different technologies compare.*

## Panel efficiency

```math
\eta = \frac{P_\text{STC}}{G_\text{STC} \cdot A}
```

- $`P_\text{STC}`$: rated power (W)
- $`G_\text{STC} = 1000\,\text{W/m}^2`$: standard test irradiance
- $`A`$: panel area (m²)

Typical efficiencies: monocrystalline Si 20–24%, polycrystalline Si 15–18%, CdTe thin-film 18–22%, PERC/TOPCon 22–25%, HJT 24–26%.

## Temperature coefficient

All silicon-based panels lose power as temperature rises. The power temperature coefficient γ<sub>P</sub> (typically −0.3 to −0.5 %/°C) describes this:

```math
P(T_c) = P_\text{STC} \cdot \left[1 + \frac{\gamma_P}{100}(T_c - 25)\right]
```

| Technology | γP (%/°C) | Notes |
| --- | --- | --- |
| Crystalline Si (mono/poly) | −0.40 | Most common panels |
| CIS / CIGS | −0.38 | Lower coefficient than Si |
| CdTe | −0.30 | Best temperature performance |
| Amorphous Si | −0.20 | Low efficiency. Not an option in the app |

[![Fig. — Power vs cell temperature, by technology](images/TempCoeffFigure.png)](https://solarharvest-platform.vercel.app/wiki#w-panel-efficiency)

Straight lines through 100% at 25 °C (STC) with slope γP. A summer rooftop cell at 65 °C loses 16% on crystalline Si but only 8% on amorphous Si — although a-Si starts from a much lower efficiency. Below 25 °C every module beats its nameplate.

[Try it live →](https://solarharvest-platform.vercel.app/wiki#w-panel-efficiency)

## Cell temperature (SAPM model)

Cell temperature depends on ambient temperature, wind speed, and irradiance. The Sandia Array Performance Model gives:

```math
T_\text{module} = G_\text{POA} \cdot e^{a + b \cdot v_w} + T_\text{amb}
```

```math
T_c = T_\text{module} + \frac{G_\text{POA}}{1000} \cdot \Delta T
```

| Mount type | a | b | ΔT | Used for |
| --- | --- | --- | --- | --- |
| open\_rack\_glass\_glass | −3.47 | −0.0594 | 3 | Ground-mount and floating |
| close\_mount\_glass\_glass | −2.98 | −0.0471 | 1 | Rooftop (close-mount) |

[![Fig. — SAPM cell temperature vs irradiance](images/SapmFigure.png)](https://solarharvest-platform.vercel.app/wiki#w-panel-efficiency)

Both lines start at ambient temperature when there is no sun and climb linearly with irradiance. The slope is e^(a + b·wind): close-mount's larger a makes it steeper, and wind flattens both. The shaded gap is the rooftop temperature penalty.

[Try it live →](https://solarharvest-platform.vercel.app/wiki#w-panel-efficiency)

> [!WARNING]
> These hourly temperatures are used by Advanced Cal. Simple Cal applies one fixed temperature difference to the whole year instead, so the two tabs give different rooftop and floating results. See [Simple Cal vs Advanced Cal](https://github.com/panupong-sri/solarharvest-platform/wiki/Simple-Cal-vs-Advanced-Cal-Why-They-Differ).

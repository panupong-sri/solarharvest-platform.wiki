*The equation that turns sunlight, temperature, and a module datasheet into an actual I-V curve.*

A flat capacity-factor estimate assumes a module just multiplies irradiance by a fixed efficiency. The Advanced Cal tab goes further: it solves the physical equation that governs how a solar cell actually converts light to current and voltage, at every one of 8760 hours in a year.

## The single-diode equation

```math
I = I_L - I_0\left(\exp\frac{V+I R_s}{a} - 1\right) - \frac{V+I R_s}{R_{sh}}
```

*Solved numerically at the maximum power point, where dP/dV = 0, to find Imp and Vmp.*

- $`I_L`$: photo-generated current — scales with irradiance
- $`I_0`$: dark saturation current — rises exponentially with cell temperature
- $`R_s,\ R_{sh}`$: series and shunt resistance
- $`a`$: modified diode ideality factor

[![Fig. — Live single-diode solve: I-V and P-V curves](images/IVCurveFigure.png)](https://solarharvest-platform.vercel.app/wiki#w-modelchain)

Each curve is the single-diode equation solved at 160 voltages with De Soto temperature/irradiance adjustments (representative 72-cell mono module, ≈374 W at STC). Irradiance mostly scales current (IL ∝ G); temperature mostly moves voltage, because I0 grows exponentially with Tc. The dot is the maximum power point the inverter’s MPPT tracks.

[Try it live →](https://solarharvest-platform.vercel.app/wiki#w-modelchain)

## Where temperature loss actually comes from

pvlib’s `calcparams_cec()` adjusts a module’s STC-rated single-diode parameters to the current cell temperature via the De Soto (2006) equations — most importantly:

```math
I_0(T_c) = I_{0,\text{ref}}\left(\frac{T_c+273.15}{298.15}\right)^{3} \exp\left[\frac{E_{g,\text{ref}}}{V_{th,\text{ref}}} - \frac{E_g(T_c)}{V_{th}(T_c)}\right]
```

*As Tc rises, I0 grows exponentially, Vmp falls, and power drops — not as a bolted-on derating factor, but as a direct consequence of the physics.*

> [!TIP]
> On the Simple Cal tab, PVGIS works out heat losses with its own model, and the rooftop or floating adjustment is a single percentage on top. In Advanced Cal, heat loss comes out of the diode equation at each hour’s cell temperature.

## The full chain

Typical-year weather → sun position → sunlight on the panel (Hay-Davies sky model) → reflection from the glass → cell temperature (SAPM) → diode parameters (CEC/De Soto) → DC power → AC power → summed over 8,760 hours. CEC inverters use the Sandia model. Custom inverters use the simpler PVWatts model. Row shading, in Polygon mode, is taken off the AC output at the end.

[![Fig. — The Advanced Cal tab's model chain, one hour at a time](images/ModelChainDiagram.png)](https://solarharvest-platform.vercel.app/wiki#w-modelchain)

Steps 2–7 are each one pvlib call, repeated for every one of the 8,760 hours in the typical year, then summed. Glass reflection is taken off between steps 3 and 5. Dual-axis trackers use a simpler sky model and skip reflection. Temperature enters twice: once to set the cell temperature, then again through the diode parameters.

[Try it live →](https://solarharvest-platform.vercel.app/wiki#w-modelchain)

> [!NOTE]
> Dual-axis trackers follow a shorter route: a simpler sky model that spreads diffuse light evenly, and no reflection loss. Treat small differences between dual-axis and other results with care.

To see this curve at work in your own design, read [Module to Grid: The Live I-V Curve](https://github.com/panupong-sri/solarharvest-platform/wiki/Module-to-Grid-The-Live-I%E2%80%90V-Curve).

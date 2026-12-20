*Solar Farm, Rooftop, and Floating (FPV) each change how the system actually behaves.*

System Type isn’t just a label — it changes the temperature model (and therefore the yield) and the CAPEX/OPEX line items used elsewhere in the tool.

## Solar Farm (ground-mounted)

Open racking on the ground, well-ventilated. This is the baseline case — no temperature correction is applied on top of the physics model.

## Rooftop (close-mounted)

Panels sit close to the roof, which restricts airflow underneath. In strong sun the cells can run 10–15°C or more hotter than on an open rack. Averaged over the year the gap is smaller, because mornings, evenings and cloudy hours heat the panels less. Rooftop panels are always fixed, so tracking is not available.

## Floating (FPV)

Panels float on water. The air there is cooler, so the cells run cooler and yield a little more: the opposite of a rooftop.

## How each tab models it

|  | Simple Cal | Advanced Cal |
| --- | --- | --- |
| Rooftop | Yield reduced by your temperature penalty (3 °C to start) × the temperature coefficient | Close-mount temperature model, every hour |
| Floating | Yield raised by your cooling effect (5 °C to start) × the temperature coefficient | Air temperature lowered by your cooling offset (5 °C to start), every hour |

[![Fig. — Same sun, three mounts, three cell temperatures](images/SystemTypesFigure.png)](https://solarharvest-platform.vercel.app/wiki#w-system-types)

Cell temperature from the SAPM model (pvlib coefficients). Power change uses crystalline-Si γP = −0.4%/°C relative to the ground-mount case. This is how Advanced Cal treats each type. Simple Cal uses a fixed temperature difference instead. The gap between rooftop and ground mount grows with irradiance and shrinks with wind — there is less trapped heat to carry away.

[Try it live →](https://solarharvest-platform.vercel.app/wiki#w-system-types)

> [!NOTE]
> Solar Farm, Rooftop, and Floating are mutually exclusive on the Simple Cal/Advanced Cal tabs — picking one clears the others, since a system can’t be close-mounted and floating at once.

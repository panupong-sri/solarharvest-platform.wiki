*A tour for comparing places and layouts, and how its numbers differ from your own design.*

The other tabs answer questions about one design. The [Solar Atlas](https://solarharvest-platform.vercel.app/#atlas) compares places, layouts and types of plant. It has its own data and never reads or changes your design.

- [World](https://solarharvest-platform.vercel.app/#world) and [Thailand](https://solarharvest-platform.vercel.app/#thailand): maps of capacity factor and LCOE.
- [Sun lab](https://solarharvest-platform.vercel.app/#sun-lab): choose one of 19 places, then tilt, turn or track the panel and watch the year recalculate.
- [Arrangements](https://solarharvest-platform.vercel.app/#arrangements): fixed, East-West and tracking, per panel and per hectare.
- [Types](https://solarharvest-platform.vercel.app/#types): farm, floating and rooftop, and what cost does to the ranking.
- [Sources](https://solarharvest-platform.vercel.app/#sources): every data source, assumption and known limit.

## How its model differs

|  | Atlas | Simple Cal and Advanced Cal |
| --- | --- | --- |
| Data | PVGIS 5.3 with ERA5 weather everywhere | PVGIS 5.2 |
| Heat | A fixed 0.4% of power per °C | PVGIS's own model on Simple Cal, full diode model on Advanced Cal |
| System losses | 14% for comparisons | Your setting on Simple Cal, simulated losses on Advanced Cal |
| Shading between fixed rows | Not counted | Counted in Polygon mode |
| Clock | Standard time, no summer time | Local time, with summer time |

## Capacity factor and LCOE maps

The capacity factor map shows sunlight and climate alone. The [LCOE](https://github.com/panupong-sri/solarharvest-platform/wiki/LCOE-vs-LCOS-Explained) map adds cost. With the same financing everywhere, it is the same picture reversed. Turn on country financing and it changes: places where borrowing is expensive can have strong sun and still costly power.

Country financing adds 70% of a country’s default spread and 30% of its equity risk premium to the discount rate. It is a simplified estimate, and real projects can borrow for more or less.

> [!NOTE]
> Use the Atlas to compare and to learn. For one real site, use Simple Cal or Advanced Cal, because a map cell can hide a valley, a coast or a city.

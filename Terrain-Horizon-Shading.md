*Why the same panel can yield less behind a mountain, even in full 'sunshine'.*

Standard irradiance models assume a flat, unobstructed horizon. In hilly or mountainous terrain, the sun is physically blocked by surrounding elevation for part of the day — especially near sunrise/sunset in winter, when the sun sits lowest in the sky.

When enabled, PVGIS builds a local horizon profile (elevation angle to the visible skyline, at several compass bearings around the site) from a digital elevation model, and zeroes out direct irradiance whenever the sun is below that profile.

[![Fig. — Sun paths against a terrain horizon](images/HorizonFigure.png)](https://solarharvest-platform.vercel.app/wiki#w-terrain-shading)

Sun paths from the same solar-position code used by the 3D layout view; the skyline is a mock ridge to the south-west. Where a path dips below the skyline (grey dashes) direct beam is zeroed, which is what PVGIS does with its DEM-derived horizon. Winter loses the most because the sun never climbs above the ridge. 'Beam lost' is weighted by clear-sky direct irradiance, not just hours.

[Try it live →](https://solarharvest-platform.vercel.app/wiki#w-terrain-shading)

| Setting | Effect |
| --- | --- |
| On (PVGIS) | Realistic yield for hilly sites — recommended for anything but flat, open terrain |
| Off | Flat unobstructed horizon assumed — will overstate yield for shaded sites, but matches a simpler back-of-envelope estimate |

> [!TIP]
> The effect is largest at high latitudes and in valleys — a site with mountains to the south in the Northern Hemisphere can lose meaningful winter generation even with a perfectly-oriented, unshaded panel. This covers hills and mountains only, not trees, buildings or shading between rows.

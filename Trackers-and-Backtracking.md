*Following the sun gives more energy per panel, at the cost of space and money.*

| Type | How it moves | What it needs |
| --- | --- | --- |
| Fixed | Never | The least space and upkeep |
| Single-axis | Turns from east to west through the day | Wider rows and motors |
| Dual-axis | Also follows the sun's height, so it always faces the sun | The most space and the highest cost |

## Backtracking

Early and late in the day, a row turned fully to the sun would shade the row behind it. The app assumes single-axis trackers turn back towards flat at those times. No panel is shaded, but each one catches less light. That lost light is what the app reports as row shading loss for trackers, and wider rows reduce it.

Trackers need much wider rows than fixed panels to reach a 1% loss, so a limit of 3–5% is more realistic when you search for a pitch.

## What each tab assumes

- On Simple Cal, single-axis trackers always turn about a horizontal north–south axis, because PVGIS does.
- On Advanced Cal, you choose the axis direction. Without a traced layout, rows are assumed to cover 40% of the ground.
- Row shading isn’t calculated for dual-axis trackers, so their yield is a little optimistic when rows are close.
- Rooftop panels are always fixed.

> [!TIP]
> The Atlas compares fixed, East-West and tracking layouts in 19 places, by panel, by hectare and by cost. See [Fixed, East-West or tracking?](https://solarharvest-platform.vercel.app/#arrangements)

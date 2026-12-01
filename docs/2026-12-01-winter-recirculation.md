# December 1, 2026 winter recirculation field note

## Winter operating configuration

The [July paired-output baseline](../README.md#baseline-control-model), [intake installation](damper-install.md), and [July field run](2026-07-12-night-extraction-run.md) document the warm-weather setup. The winter configuration uses the same Home Assistant switch names with a different airflow arrangement.

- The exterior damper opening is sealed for winter. The plug still named `switch.damper_switch` now powers the indoor box fan, which generally runs except when paused for meetings.
- The turbine blower on `switch.blower_switch` discharges into the shop at ceiling level, above and to the side of the propane heater. The winter trial tests how that airflow changes work-height temperature while the box fan is already running.
- The winter vacancy rule turns on the box fan and turns off the separate portable space heater after one continuous hour with both shop doors closed and both indoor motion sensors clear. This rule is separate from the July nighttime extraction controls.

## Observed temperature gradients

Home Assistant hourly averages from November 1 through December 1, 2026 were aligned in America/New_York. Daytime is defined as 08:00 to 20:00. The upper sensor is in the insulated lift pocket, and the lower comparison sensor is at normal work height.

| Daytime sample | Hours | Lift pocket at least 5°F warmer than work height |
| --- | ---: | ---: |
| All matched daytime readings | 367 | 76 |
| Work height below 60°F | 112 | 9 |
| Outdoor temperature at or below 45°F | 61 | 0 |

There was no recorded turbine-blower runtime during this sample. The observations characterize the temperature difference available to mix. They do not establish how much warming the turbine blower can deliver at work height.

## Trial protocol

**Status as of December 1, 2026.** Trial automation drafted. Installation, qualifying runs, and results are pending.

- Allow at most one daytime attempt per day while the test automation is enabled. Start with both shop doors closed, the box fan on, the turbine blower off, work height below 72°F, outdoors at least 10°F cooler than work height, and the lift pocket at least 5°F warmer than work height.
- Establish a 15-minute baseline, run the turbine blower for up to 20 minutes, then observe a 15-minute follow-up with the turbine off. Keep the box fan running across all phases. Stop the powered phase early if a shop door opens, the box fan stops, either electric heat switch changes state, or the required work-height or outdoor temperature conditions fail.
- Export the floor, work-height, lift-pocket, and outdoor temperatures along with turbine-blower switch state and watts from Home Assistant History. Use the blower transitions to align the phases.
- Compare the work-height trend during the baseline with the trend during the powered phase. Check how much of the change remains after the follow-up and whether the lift-pocket-to-work-height gap narrows. Record interrupted runs and any known changes in propane output when interpreting the results.

Append measured runs to the engineering record once the exports are available.

# Motion Lighting

> A configurable Home Assistant automation blueprint that turns lights on when motion is detected and turns them off after a period without motion.

[![GitHub repository](https://img.shields.io/badge/GitHub-Repository-181717?logo=github)](https://github.com/ricfio/ha-blueprint-motion-lighting)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/ricfio/ha-blueprint-motion-lighting/blob/main/LICENSE)

## Overview

Motion Lighting is designed for rooms, hallways, bathrooms, entrances, and other areas where lights should respond automatically to one or more motion sensors.

The blueprint supports:

- one or more motion sensors;
- one or more target lights;
- an optional ambient-light (lux) condition;
- a configurable no-motion timeout;
- optional turn-on transitions;
- optional turn-off transitions;
- optional turn-on brightness;
- optional debug logging;
- cancellation when a managed light is turned off manually.

Only lights that are off when motion is detected are selected for that activation cycle. This prevents the automation from taking ownership of lights that were already on.

## Requirements

- Home Assistant with blueprint support.
- At least one `binary_sensor` representing motion or occupancy.
- At least one `light` entity to control.
- For lux control, a numeric `sensor` that reports illuminance in lux.

## Installation

### Import from a published URL

Import the blueprint directly into Home Assistant using this URL:

```text
https://raw.githubusercontent.com/ricfio/ha-blueprint-motion-lighting/main/blueprints/automation/motion-lighting.yaml
```

In Home Assistant:

1. Open **Settings → Automations & scenes → Blueprints**.
2. Select **Import Blueprint**.
3. Paste the raw URL of `motion-lighting.yaml`.
4. Confirm the import.

Alternatively, use the **Import Blueprint** button below:

[![Import Blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fricfio%2Fha-blueprint-motion-lighting%2Fmain%2Fblueprints%2Fautomation%2Fmotion-lighting.yaml)

### Install manually

Copy the blueprint file to:

```text
config/blueprints/automation/<your_namespace>/motion-lighting.yaml
```

Then reload automations or restart Home Assistant if the blueprint does not appear immediately.

## Configuration

Create an automation from the **Motion Lighting** blueprint and configure the following inputs.

| Input | Default | Description |
| --- | ---: | --- |
| Motion Sensors | — | One or more motion or occupancy `binary_sensor` entities that trigger the automation. |
| Target Lights | — | One or more `light` entities controlled by the automation. |
| Turn off delay | `60 s` | Time without motion before the selected lights are turned off. Range: `0–3600 s`. |
| Use Lux Control | `false` | Only turn lights on when the measured illuminance is below the configured threshold. |
| Lux Sensor | — | Numeric illuminance sensor used when lux control is enabled. |
| Lux Threshold | `50 lx` | Maximum illuminance at which the lights may be turned on. Range: `0–2000 lx`. |
| Use Transitions (on) | `true` | Apply a transition when turning lights on. |
| Turn On Transition | `1 s` | Turn-on transition duration. Range: `0–10 s`. |
| Use Brightness Control | `true` | Apply the configured brightness when turning lights on. |
| Brightness at Turn On | `30%` | Brightness used when turning lights on. Range: `1–100%`. |
| Use Transitions (off) | `true` | Apply a transition when turning lights off. |
| Managed Light State Changes | `Remove only the changed light` | Choose whether a managed light changing to on or off removes only that light from the cycle or cancels the whole cycle. Changes made by users and other automations are treated the same. |
| Turn-Off Countdown Timer | — | Optional `timer` helper that exposes the countdown while managed lights are waiting to turn off. Create a separate helper for each blueprint automation. |
| Turn Off Transition | `2 s` | Turn-off transition duration. Range: `0–10 s`. |
| Log Debug | `false` | Write diagnostic messages to the Home Assistant system log. |

## Runtime behavior

1. A configured motion sensor changes to `on`.
2. The automation confirms that at least one configured motion sensor is currently active.
3. It selects only target lights currently in the `off` state.
4. If lux control is enabled, it checks that the configured lux sensor has a numeric value below the threshold.
5. The selected lights are turned on using the configured options.
6. The automation waits until all configured motion sensors are `off`.
7. The no-motion timer starts. New motion resets the timer after all motion sensors become inactive again.
8. When the timer expires, the lights managed by that cycle are turned off.

By default, a managed light changing to `on` or `off` during the active cycle removes only that light from the cycle. Set **Managed Light State Changes** to **Cancel the entire cycle** to stop automatic turn-off actions for all lights in that cycle. The blueprint detects state transitions, not their source, so a transition caused by another automation is treated the same as one caused by a user. A brightness change that leaves the light state as `on` does not count as a state transition.

### Turn-off countdown helper

The optional **Turn-Off Countdown Timer** input lets the automation update a Home Assistant `timer` helper while managed lights are waiting to turn off. Create a timer helper under **Settings → Devices & services → Helpers**, then select it in the blueprint. The timer starts after all motion sensors become inactive, is restarted after subsequent motion, and is cancelled if the cycle ends early. Leave the input empty to disable countdown reporting. Use a separate timer helper for each automation instance.

The timer entity indicates whether a countdown is active and exposes its remaining time for use in a Timer card or other automations.

## Lux control

Lux control is disabled by default. When enabled, the blueprint requires:

- a configured lux sensor;
- a numeric sensor state;
- a value lower than the configured threshold.

If the lux sensor is missing, unavailable, non-numeric, or at or above the threshold, the lights are not turned on for that motion event.

## Concurrency

The automation uses `mode: single` and silently ignores new triggers while an existing activation cycle is running. Motion is still monitored within the active cycle and extends the no-motion timeout as appropriate.

## Troubleshooting

### The blueprint is not visible

- Confirm that the file is located under `config/blueprints/automation/`.
- Reload automations or restart Home Assistant.
- Check the Home Assistant logs for YAML or blueprint validation errors.

### The lights do not turn on

- Confirm that the motion sensor changes to `on`.
- Confirm that the target lights are currently `off`.
- If lux control is enabled, verify the lux sensor entity and numeric state.
- Check that the selected entities are available.
- Temporarily enable **Log Debug** and inspect the Home Assistant system log.

### The lights turn off too soon or too late

Check the **Turn off delay** value and confirm that all configured motion sensors return to `off`. The timer starts only after no configured motion sensor remains active.

## Limitations

- The blueprint controls only `light` entities.
- Lux control is evaluated when the automation is triggered; it does not continuously monitor lux while the lights are on.
- The automation is intentionally single-instance: a new trigger does not start a second concurrent cycle.
- Device-specific support for brightness and transitions depends on the capabilities of the target light entities.

## Version

Current release: **0.2.0**.

Project repository: [ricfio/ha-blueprint-motion-lighting](https://github.com/ricfio/ha-blueprint-motion-lighting).

This project follows Semantic Versioning for released versions where practical:

- `MAJOR` for incompatible behavior or configuration changes;
- `MINOR` for backward-compatible features;
- `PATCH` for backward-compatible fixes and documentation changes.

## Contributing

Before submitting a change:

1. Keep the change focused.
2. Preserve existing blueprint inputs unless a breaking change is intentional.
3. Validate the YAML and test the affected behavior in Home Assistant.
4. Update this README whenever configuration or runtime behavior changes.
5. Do not include credentials, private entity IDs, or installation-specific data.

## License

Released under the [MIT License](LICENSE).

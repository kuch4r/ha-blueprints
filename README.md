# ha-blueprints

Home Assistant blueprints.

## Controller - IKEA E2201 RODRET Dimmer

Based on [EPMatt/awesome-ha-blueprints `ikea_e2201.yaml`](https://github.com/EPMatt/awesome-ha-blueprints/blob/main/blueprints/controllers/ikea_e2201/ikea_e2201.yaml) (version 2025.03.20c).

Change: the ZHA "button down release" triggers listen for `command: stop_with_on_off` instead of `command: stop` (cluster 8, endpoint 1), matching what the RODRET sends over ZHA.

[![Open your Home Assistant instance and show the blueprint import dialog.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fkuch4r%2Fha-blueprints%2Fmain%2Fblueprints%2Fcontrollers%2Fikea_e2201%2Fikea_e2201.yaml)

Or import manually: `https://raw.githubusercontent.com/kuch4r/ha-blueprints/main/blueprints/controllers/ikea_e2201/ikea_e2201.yaml`

## Button+ v2 - Modular display blueprints

Blueprints for [Button+](https://button.plus) v2 (firmware 2.x+, MQTT with default topics enabled). Requires HA 2025.4+ and the MQTT integration.

**How it works**
- Brightness and page switching are the core; every other feature is a separate module blueprint (typically one Button+ page per module).
- To enable a module on a Button+, create an automation from the module blueprint and enter that device's name (as in its MQTT topics `buttonplus/<device>/...`). Create one automation per module per device; a device only gets the modules you create.
- In each automation you map the module's functions to your layout: display item IDs (as configured on the Button+) and button IDs in `<button>-<page>` form (e.g. `6-1`). Leave a field empty to not use that function.
- LED indicators are set per button: any button with an LED can be used, including the 2 buttons on the display module (the screen itself has no separate LED).

| Module | What it does | Import |
|---|---|---|
| Core - Display brightness and pages | Night dimming (fixed times, sun, or lux sensor on a log scale) via `brightness/set` and/or `number` entities, plus display/bar buttons to switch between Button+ pages via `page/set`. | [![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fkuch4r%2Fha-blueprints%2Fmain%2Fblueprints%2Fautomation%2Fbuttonplus%2Fcore_brightness.yaml) `https://raw.githubusercontent.com/kuch4r/ha-blueprints/main/blueprints/automation/buttonplus/core_brightness.yaml` |
| Thermostat | Current/target temperature on display items, +/- buttons change the target, a disable button toggles the `climate` entity off/on (red LED while off), +/- buttons lit orange while heating, a window LED button (blue while any window sensor is open). | [![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fkuch4r%2Fha-blueprints%2Fmain%2Fblueprints%2Fautomation%2Fbuttonplus%2Fmodule_thermostat.yaml) `https://raw.githubusercontent.com/kuch4r/ha-blueprints/main/blueprints/automation/buttonplus/module_thermostat.yaml` |
| Weather | Outdoor temperature from a sensor, plus forecast condition, max/min temperature, max wind and rain chance. Previous/next buttons browse the forecast days; returns to today after a timeout. | [![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fkuch4r%2Fha-blueprints%2Fmain%2Fblueprints%2Fautomation%2Fbuttonplus%2Fmodule_weather.yaml) `https://raw.githubusercontent.com/kuch4r/ha-blueprints/main/blueprints/automation/buttonplus/module_weather.yaml` |
| Light scenes | 2-6 scenes, one button each (matched by order). The button of the last activated scene is lit white. Optional cycle button and active-scene display item. | [![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fkuch4r%2Fha-blueprints%2Fmain%2Fblueprints%2Fautomation%2Fbuttonplus%2Fmodule_scenes.yaml) `https://raw.githubusercontent.com/kuch4r/ha-blueprints/main/blueprints/automation/buttonplus/module_scenes.yaml` |
| Clock and notifications | Time and date display items. Notifications are open items of a to-do list (e.g. Local To-do); optionally HA persistent notifications are mirrored into it. Indicator LEDs (wall, yellow) while unread; next/read buttons browse and complete items. | [![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fkuch4r%2Fha-blueprints%2Fmain%2Fblueprints%2Fautomation%2Fbuttonplus%2Fmodule_clock_notifications.yaml) `https://raw.githubusercontent.com/kuch4r/ha-blueprints/main/blueprints/automation/buttonplus/module_clock_notifications.yaml` |

**Adding a module:** a new blueprint in `blueprints/automation/buttonplus/` named `module_<name>.yaml` that takes `device_name` and `topic_prefix` inputs, takes display item / button IDs as optional text inputs, listens to `<prefix>/<device>/button/+/pushbutton` and ignores buttons it isn't mapped to, and publishes to `.../displayitem/<id>/value/set`, `.../displayitem/<id>/unit/set` and `.../button/<id>/led/<front|wall>/rgb/set`.

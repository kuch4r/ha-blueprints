# ha-blueprints

Home Assistant blueprints.

## Controller - IKEA E2201 RODRET Dimmer

Based on [EPMatt/awesome-ha-blueprints `ikea_e2201.yaml`](https://github.com/EPMatt/awesome-ha-blueprints/blob/main/blueprints/controllers/ikea_e2201/ikea_e2201.yaml) (version 2025.03.20c).

Change: the ZHA "button down release" triggers listen for `command: stop_with_on_off` instead of `command: stop` (cluster 8, endpoint 1), matching what the RODRET sends over ZHA.

[![Open your Home Assistant instance and show the blueprint import dialog.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fkuch4r%2Fha-blueprints%2Fmain%2Fblueprints%2Fcontrollers%2Fikea_e2201%2Fikea_e2201.yaml)

Or import manually: `https://raw.githubusercontent.com/kuch4r/ha-blueprints/main/blueprints/controllers/ikea_e2201/ikea_e2201.yaml`

## Button+ v2 - Display night dimming

Dims the Button+ v2 displays at night (fixed times or sunset to sunrise) and restores day brightness in the morning. Alternatively it follows an illuminance (lux) sensor, scaling brightness between the night and day values. It re-applies the right brightness on HA start and when a display comes back online. Select the `number.*_brightness_*_display` entities from the [Button+ integration](https://github.com/koenhendriks/ha-button-plus).

[![Open your Home Assistant instance and show the blueprint import dialog.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fkuch4r%2Fha-blueprints%2Fmain%2Fblueprints%2Fautomation%2Fbuttonplus_display_night_dimming%2Fbuttonplus_display_night_dimming.yaml)

Or import manually: `https://raw.githubusercontent.com/kuch4r/ha-blueprints/main/blueprints/automation/buttonplus_display_night_dimming/buttonplus_display_night_dimming.yaml`

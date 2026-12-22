# ESPHome Fireplace Controller

A three-button wall controller prototype for the millivolt gas stove at Stargazer's Summit, built around the M5Stack BASIC v2.7 and Home Assistant.

**Status: bench-test firmware, not validated for connection to a gas appliance.** `gas-stove-controller.yaml` is taken from the ESPHome configuration for the prototype, with credentials replaced by `!secret` references. Do not use it as a safety system or connect it to a gas valve before the appliance manufacturer and a qualified installer confirm the approved control interface and the hardware and software have passed the tests in [Commissioning](docs/commissioning.md).

## Features

- Three physical buttons: subtract ten minutes, on/off (30-minute local start), add ten minutes; maximum 120 minutes remaining.
- 320 × 240 screen with OFF on black, a dark-red background and monochrome flame glyph tinted orange during a heat request, basement temperature, and an Out of Order indication.
- Native encrypted ESPHome API, OTA updates, Home Assistant power control, one-minute runtime slider, remaining-time telemetry and diagnostic reboot buttons. No device web page.
- Out of Order lockout, kept across reboots, that rejects every start path. A new installation starts unlocked.
- Display wake at 100% for button activity, power restoration and boot on external power; 20 seconds later, 40% on external power or off on battery.
- Motion, a heat start or a lockout change wakes the display at 40%, on external power only.
- The display turns off 30 minutes after the last activity, but not while motion or heat is active.
- IP5306 battery estimate, USB power and charge-full telemetry.
- Remaining time is saved to flash. Heat resumes after power loss only if **Fireplace Resume After Power Loss** is switched on (off by default).

## Repository layout

| Path | Purpose |
| --- | --- |
| `gas-stove-controller.yaml` | ESPHome bench configuration |
| `secrets.example.yaml` | Local secrets template; never commit real credentials |
| `docs/hardware.md` | Tested board, pin map, power, relay decisions |
| `docs/firmware.md` | Architecture, behavior, persistence and troubleshooting |
| `docs/home-assistant.md` | HA setup and entity/service mapping |
| `docs/commissioning.md` | Test matrix and safety gates |
| `docs/development-history.md` | Chat-derived development history and unresolved work |
| `CHANGELOG.md` | Repository changes |

## Build and install (bench only)

1. Keep the stove disconnected. Use a test LED or isolated bench load rather than the appliance.
2. Copy the YAML into the ESPHome configuration directory in Home Assistant. Add the keys from `secrets.example.yaml` to ESPHome's `secrets.yaml` and fill them in. Never commit that file.
3. Check the Home Assistant entity IDs for temperature and motion in the YAML. The temperature source is expected to be in °F.
4. Validate and compile. Via CLI: `esphome config gas-stove-controller.yaml`, then `esphome compile gas-stove-controller.yaml`. Fonts and external components need network access at compile time.
5. Flash to the bench controller. Adopt it in HA and check the actual entity IDs. Complete the test matrix before considering any real appliance connection.

The remote repository is public. Rotate credentials that appeared in the development chat before deployment; this repository contains placeholders, not those values. No license has been selected by the owner.

## References

- [M5Stack BASIC v2.7](https://docs.m5stack.com/en/core/Basic_v2.7)
- [ESPHome core configuration](https://esphome.io/components/esphome/)
- [ESPHome template switch](https://esphome.io/components/switch/template/)
- [ESPHome global variables](https://esphome.io/components/globals/)
- [ESPHome native API](https://esphome.io/components/api/)
- [IP5306 community component](https://github.com/ssieb/custom_components)

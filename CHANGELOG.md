# Changelog

## 2026-12-22

- Added the ESPHome configuration for the prototype, with credentials and device address moved to `secrets.yaml`.
- Out of Order now blocks the slider and `start_for` as well as the buttons and Power switch.
- Lockout switch no longer replays its own saved state at boot.
- Removed the device web page (`web_server`).
- Display now times out after boot and button presses, not only after motion.
- Motion no longer wakes the display on battery; boot wake no longer waits for Home Assistant.
- Heat start and lockout changes wake the display; it stays on while heat runs on external power.
- Center button debounced like the other two.
- Added reset-reason and connection-status diagnostics.
- Flashed to the prototype over the air; bench tests in the commissioning list are still pending.

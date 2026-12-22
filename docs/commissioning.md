# Bench test and commissioning checklist

This checklist is **not certification**. All software tests must be performed with no gas appliance connected (use an LED, test load or contact continuity instrument). The current revision has not been flashed or bench tested.

| Scenario | Expected result | Status |
| --- | --- | --- |
| First boot/no saved flag | Output OFF; lockout OFF | Pending |
| Unlock; center button | Output ON; 30 minutes; red display | Pending |
| Center again / HA stop / slider 0 | Output OFF; timer and checkpoint zero | Pending |
| Left/right | Adjust by 10; clamp 0–120 | Pending |
| HA slider | Any integer 0–120; state reflects actual requested timer | Pending |
| HA power ON | Starts only when unlocked and minutes are set | Pending |
| Lockout while active | Stops immediately, zeros timer | Pending |
| Lockout on: local, number, power and API starts | All rejected | Pending |
| Reboot after enabling lockout | Flag still ON, output OFF | Pending |
| Reboot after disabling lockout | Flag still OFF, output OFF | Pending |
| Countdown | First decrement after full minute, expires at zero | Pending |
| 10-minute checkpoint | Remaining time saved at crossing | Pending |
| Reboot mid-timer, resume off | Output OFF; saved minutes restored | Pending |
| Reboot mid-timer, resume on | Heat resumes after HA reconnects, never while locked out | Pending |
| USB removal/reapplication | No unexpected relay transition; screen off after 20 s on battery, wakes upon return | Original capacitor test passed; system retest pending |
| Both HA motion sensors idle for 30 min | Display off; motion on either wakes it on external power | Pending |
| Boot with no motion, or one button press, then 30 min idle | Display off | Pending |
| Motion on battery | Display stays off | Pending |
| Heat running for more than 30 min on external power | Display stays on; off 30 min after heat ends | Pending |
| Boot with Home Assistant unreachable | Display wakes on external power | Pending |
| Unplug USB, press a button within 20 s | Full 20 s wake, then off | Pending |
| Buttons on battery | Screen wakes at 100%, off after 20 seconds | Pending |
| HA unavailable, Wi-Fi disconnect, OTA/resets | No unintended heat; local shutdown remains functional | Pending |
| Rapid power cycling, very low battery, exhausted battery | Physical contacts reliably open on controller power loss; no startup pulse | Pending |
| Firmware hang and relay failure | Independent appliance protection verified by qualified installer | Pending |

For persistence tests, wait longer than the configured flash write interval (10 s) before reboot; also deliberately test sudden outage sooner to establish stale-data risk. Check serial logs and physical output with a meter, not just HA state. A successful preferences write of some items is not proof which value was written.

## Before appliance connection

- Record actual stove model and approved accessory/thermostat interface; obtain installer/manufacturer acceptance.
- Verify relay module type, contact ratings at actual millivolt load, hardware default-off behavior, output pin state during early boot/brownout, enclosure and power supply suitability.
- Verify truly independent appliance shutoff/overtemperature mechanisms; do not rely on the ESP32, Wi-Fi, HA, software lockout or checkpoint alone.
- Review unattended/remote start and rental-property requirements; do not enable automatic restart or virtual thermostat without this review.
- Measure battery draw, charger transitions and regulator capacity with the final relay and enclosure.
- Rotate API, OTA and fallback credentials; use a dedicated restricted IoT network.

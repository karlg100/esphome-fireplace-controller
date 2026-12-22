# Project development history

Reconstructed from the conversation and serial captures. Dates of the recorded debug runs: November 2, 2025. Initial Git preparation: December 22, 2026.

1. Original goal: replace wood stove with a millivolt gas stove; wall UI for guests, HA remote control for backup heat; single M5Stack BASIC v2.7 installed on wall with two thermostat wires planned.
2. Early ESPHome configuration used ILI9342, GPIO26 and a 60-minute local timer. Button inputs rejected pull-up mode; moving inverted inside pin corrected validation. Display printf required color before alignment. The prototype moved to M5CORE/mipi_spi, GPIO19 and a 30-minute local start.
3. UI went from 0 min to OFF, with black/dark red backgrounds. Flame bitmaps were tried; Noto Sans Symbols 2 lacked the requested codepoint. Noto Emoji was compiled successfully and later increased to 52 px, 8 bpp. Header became Stargazer's Summit with basement temperature.
4. Added HA remote power, maintenance switch, minutes sensor, minute slider (intentionally step 1), event publishing, backlight control and remote restart.
5. Added 100% button bump and 20-second timeout; idle brightness reduced intentionally to 40%. Two HA motion sensors provide a shared 30-minute inactivity timer. Latest house sensor is mountain_house_motion.
6. AXP2101 returned I²C NACKs. Scan found 0x75; ssieb/custom_components IP5306 worked and provided battery estimate, charger-connected and charge-full. Power loss initially rebooted the board. Owner reported the 1500 µF capacitor on 5 V eliminated the reboot under tested conditions.
7. Timer NVS restore initially reported zero even after flash writes. November 2 15:58 capture showed setup turning the GPIO relay OFF and saving zero. Removing the zero assignment in the relay's off callback fixed the timer per owner.
8. Lockout similarly failed to restore. November 2 16:13 and 16:31 captures show template switch restoring OFF; the latter explicitly logs saving ooo_flag=0 during setup after a prior save of 1. A proposed boot guard only guarded the save action, not the assignment; it was not confirmed fixed.
9. Battery expansion, lower draw relay and capacitor-assisted latching reset discussed. No final relay or battery purchase or completed hardware verification is recorded. Non-latching normally-open is the preferred safety behavior; magnetic latching modules retain contact position without supply.
10. December 2026: the configuration was taken from Home Assistant ESPHome. Lockout now blocks all starts, the device web page was removed and credentials moved to secrets. See CHANGELOG.

Raw historical serial captures and mockups are not included in this public repository: they are already in the conversation, and captures include network identifiers.

# DroidScout changelog

## 1.0.2 - November 30, 2026
- Fixed: on some Snapdragon phones (including US Galaxy S26 models) the Thermal card and problem strip said a chip was hot at 105 °C (221 °F). The reading came from a power-limit sensor that sits in the same list as the temperature sensors but isn't a temperature. DroidScout now skips those sensors, and a single sensor claiming 100 °C or more while Android says the phone is cool is shown as "reading looks wrong" and never raises an alarm.

## 1.0.1 - November 30, 2026
- Fixed: the processor could show an internal ID (for example "221f") instead of its name on some phones, including US Galaxy S26 models. DroidScout now checks every place Android keeps the chip's model code, and the Processor page lists them all under "Chip ID codes".
- New: automatic updates. DroidScout checks GitHub every 6 hours, even while it's closed (Settings > Check for updates every). After this update, new versions install by themselves on Android 12 and newer - in the background, or as you leave DroidScout if it's open (Settings > Install updates automatically).

## 1.0.0 - November 30, 2026
First release.
- Summary with a problem strip (red / yellow, tap for the page that explains it) and a card with a picture for every part of the phone.
- Live core meter on the right edge of every page.
- Pages: Device, Processor, Memory, Storage, Battery, Thermal, Display, Graphics, Cameras, Sensors, Network, Security, Apps. Live pages update in place.
- Speed tests: processor (one core and all cores), storage, internet (Cloudflare).
- Share or copy a full text report, problems first.
- Settings: theme, °F / °C, core meter, refresh speed, keep screen on, and every warning limit (battery and chip temperatures, storage, patch age, battery health, Wi-Fi signal). All take effect immediately.
- Checks GitHub for updates (at most once a day) and installs them with your OK, after checking the download's fingerprint.

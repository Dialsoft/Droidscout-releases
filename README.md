# DroidScout – System Information for Android

**DroidScout** shows everything about an Android phone or tablet on one screen, in plain English, with anything that needs attention at the top in red or yellow. It's WinFo's little brother, for your pocket.

**[⬇ Download DroidScout.apk](https://github.com/Dialsoft/droidscout-releases/raw/main/DroidScout.apk)** (Android 8.0 and newer, under 1 MB) · [What's new](CHANGELOG.md)

🌐 **[dialsoft.com/droidscout](https://dialsoft.com/droidscout)**: the DroidScout page, with the explainer video and install steps · 📘 **[User manual (PDF)](DroidScout-User-Manual.pdf)** · 🎬 [Explainer video (MP4)](https://github.com/Dialsoft/droidscout-releases/raw/main/DroidScout-explainer.mp4)

## Install
1. On the phone, open **dialsoft.com/droidscout** (or this page) and tap **Download DroidScout**.
2. Open the download. The first time, Android asks you to allow your browser to install apps: tap **Settings**, switch on **Allow from this source**, and go back.
3. Tap **Install**. If Google Play Protect asks, let it scan the app; if it calls DroidScout an unknown app, tap **More details → Install anyway**.

Technicians can also run `adb install DroidScout.apk` from a PC. DroidScout checks for its own updates and installs them with your OK.

## Features
- **Summary**: problems first (no screen lock, old security patch, overheating, worn battery, nearly full storage, weak Wi-Fi, USB debugging), then a card with a picture for every part of the phone.
- **Live core meter** down the right edge of every page.
- **Processor**: chip name, core types (prime / performance / efficiency), live per-core speeds, instruction sets, speed test.
- **Memory** and **Storage**: RAM in use, virtual memory, free space, storage type, storage speed test.
- **Battery**: live current and watts, what the charger offers, temperature, estimated health, charge cycles.
- **Thermal**: Android's heat status, headroom, battery and chip temperatures, whether the processor is held back. All live.
- **Display, Graphics, Cameras, Sensors**: resolution and refresh rates, GPU and Vulkan, every camera's lens and video, every sensor (watch any one live).
- **Network**: Wi-Fi network and the **access point's MAC (BSSID)**, signal, band and channel, Wi-Fi standard and security, IP, gateway, DNS, private DNS, public IP, cellular, internet speed test.
- **Security**: patch age, screen lock, encryption, verified boot, bootloader, Knox warranty bit, root, the secure chip, and apps with powerful access.
- **Apps**: everything installed, newly installed, and apps that didn't come from an app store.
- Tap any line for a plain-English explanation; share a full text report; light and dark; every warning limit is a setting.

## Files
| File | What it is |
|---|---|
| `DroidScout.apk` | The app |
| `latest.json` | Update feed read by DroidScout and dialsoft.com (version, download link, SHA-256 fingerprint) |
| `DroidScout-User-Manual.pdf` | The user manual |
| `DroidScout-explainer.mp4` | The explainer video |
| `CHANGELOG.md` | What changed in each version |

Every release is signed with Dialsoft's key; Android only installs an update that's signed with the same key. Only download DroidScout from dialsoft.com or this page.

© 2026 Dialsoft LLC, Wharton, New Jersey. Android is a trademark of Google LLC. Droid is a trademark of Lucasfilm Ltd. DroidScout is not affiliated with Google, Samsung or any phone maker.

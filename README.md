# Fuji Recipe Bench

Direct USB-C custom film recipe workbench for Fujifilm X-Series & GFX cameras on macOS.

[![Downloads](https://img.shields.io/github/downloads/outlawcode/fuji-recipe-bench/total?style=flat-square&color=D42E25&label=Downloads)](https://github.com/outlawcode/fuji-recipe-bench/releases)
[![Latest Release](https://img.shields.io/github/v/release/outlawcode/fuji-recipe-bench?style=flat-square&color=222428&label=Version)](https://github.com/outlawcode/fuji-recipe-bench/releases/latest)
![Platform](https://img.shields.io/badge/macOS-14%2B%20Universal%20(Apple%20Silicon%20%26%20Intel)-595C63?style=flat-square)

**[Download Fuji Recipe Bench v2.2 (.dmg)](https://github.com/outlawcode/fuji-recipe-bench/releases/latest/download/Fuji-Recipe-Bench-2.2-Universal.dmg)** — 3.4 MB Universal Binary (Apple Silicon & Intel)

![Fuji Recipe Bench Preview](Fuji-Recipe-Bench-Preview.png)

---

## Features

- **Direct USB-C Sync (`C1–CN`):** Read, compare, back up, and send custom recipe banks directly to your Fujifilm camera over USB PTP (`ImageCaptureCore`) with 100% readback verification.
- **Universal Fujifilm Support:** Supports X-Trans IV, V, VI & GFX cameras (from X-Pro3 & X100V up to X100VI, X-T5, X-T6, X-S20, X-M5, and GFX bodies), automatically adapting slot counts (`C1–C4`, `C1–C6`, `C1–C7`, or higher) and supported Film Simulations.
- **1,000+ Community Recipes & Real Sample Photos:** Browse 1,034 recipes including 630+ entries with real photographs shot on Fujifilm cameras. Swipe horizontally on trackpad/mouse to flip multiple sample shots, or zoom in with pinch, double-click, or the high-res Lightbox.
- **Zero-Lag Filter (`Clean / No-Lag Random`):** Optional filter keeps Grain Off and Clarity at `0` to prevent the ~1-second *"STORING…"* pause on X-Trans IV/V bodies.
- **Tactile Hardware Controls:** Rotary Custom Bank & Highlight/Shadow dials, 8-way Focus Lever joystick for White Balance Shift (`R / B`), knurled command thumbwheels, and haptic feedback.
- **Automatic Backups:** Automatically archives your existing `C1–CN` banks (`.json`) and full camera settings (`.DAT`) to `~/Documents/FujiX100VStudio/Backups/` before sending changes.

---

## Installation

1. Download **`Fuji-Recipe-Bench-2.2-Universal.dmg`** from the [Latest Release](https://github.com/outlawcode/fuji-recipe-bench/releases/latest).
2. Open the `.dmg` and drag **Fuji Recipe Bench.app** into **Applications**.
3. **First launch on macOS (Gatekeeper):** Because this independent release is not notarized with a paid Apple Developer ID yet, macOS may block the first launch:
   - Open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway** next to *Fuji Recipe Bench*.
   - Or run once in Terminal:
     ```zsh
     xattr -dr com.apple.quarantine "/Applications/Fuji Recipe Bench.app"
     ```

---

## Camera USB Setup

Before connecting your Fujifilm camera via USB-C:

1. On your camera, open:
   `MENU/OK → SET UP → CONNECTION SETTING → PC CONNECTION MODE`
   *(or `Network/USB → CONNECTION MODE` on newer bodies)*
2. Select **`USB RAW CONV. / BACKUP RESTORE`**.
3. Power off the camera, plug in a USB-C data cable directly to your Mac, and power it back on. Quit Apple Photos or Preview if they open automatically.
4. Click **Scan** (`⌘R`) in Fuji Recipe Bench.

---

## Safety & Privacy

- **Hardware-safe:** Only sends standard PTP `SetDevicePropValue` writes to the 17 custom recipe bank registers (`0xD18C–0xD1A4`). Never modifies firmware, shutter count, or system NVRAM, and refuses writes if the camera is not in a valid USB mode.
- **Local-first & Private:** Zero analytics, zero telemetry, zero cookies. The only network requests are HTTPS image fetches for recipe sample photographs (with local disk caching).

---

## Recipe & Photography Credits

All film simulation recipes and sample photographs remain the copyright of their respective creators and photographers, including:

- [Fuji X Weekly](https://fujixweekly.com) (Ritchie Roesch)
- [Film.Recipes](https://film.recipes) Community Archive
- OpenFuji & Fujifilm community contributors (Reggie Ballesteros, Mike Chudley, Ant Studio, and photographers worldwide)

Sample photographs are loaded on demand via HTTPS from their original public hosts and are not bundled inside the application. For attribution updates or removal requests, please email `outlawcode@gmail.com`.

---

## Author & Copyright

Created by **outlawcode** (`outlawcode@gmail.com`).
Copyright © 2026 outlawcode. All rights reserved.

*Independent utility for Fujifilm X-Series & GFX photographers. Not affiliated with or endorsed by FUJIFILM Corporation.*

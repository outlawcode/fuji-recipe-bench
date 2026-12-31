<p>
  <img src="AppIcon.png" width="76" alt="Fuji Recipe Bench Icon" />
</p>

# Fuji Recipe Bench (macOS)

Direct USB-C custom film recipe workbench for Fujifilm X-Series & GFX cameras on macOS.

[![Downloads](https://img.shields.io/github/downloads/outlawcode/fuji-recipe-bench/total?style=flat-square&color=D42E25&label=Downloads)](https://github.com/outlawcode/fuji-recipe-bench/releases)
[![Latest Release](https://img.shields.io/github/v/release/outlawcode/fuji-recipe-bench?style=flat-square&color=222428&label=Version)](https://github.com/outlawcode/fuji-recipe-bench/releases/latest)
![Platform](https://img.shields.io/badge/macOS-14%2B%20Universal-595C63?style=flat-square&logo=apple&logoColor=white)
[![Windows Edition](https://img.shields.io/badge/Windows-10%2F11%20Edition-222428?style=flat-square&logo=windows&logoColor=white)](https://github.com/outlawcode/fuji-recipe-bench-windows)
[![Website](https://img.shields.io/badge/Website-Landing%20Page-D8A25E?style=flat-square)](https://outlawcode.github.io/fuji-recipe-bench/)

**[Download Fuji Recipe Bench v2.6.0 (.dmg)](https://github.com/outlawcode/fuji-recipe-bench/releases/latest/download/Fuji-Recipe-Bench-2.6.0-Universal.dmg)** — Universal Binary (Apple Silicon & Intel, macOS 14+)

> **Looking for Windows or a quick camera check?** Visit the **[Landing Page](https://outlawcode.github.io/fuji-recipe-bench/)** or download the Windows 10/11 edition at **[outlawcode/fuji-recipe-bench-windows](https://github.com/outlawcode/fuji-recipe-bench-windows)**.

![Fuji Recipe Bench Preview](Fuji-Recipe-Bench-Preview.png)

---

## Features

- **Darkroom — Develop RAW (`.RAF`) & JPEG (`⌘E`):** Opens in a dedicated resizable, expandable window that keeps your loaded folder, selections, and edits persistent. Browse large shoots in **Contact Sheet Grid (`G`)** or **Loupe + Filmstrip**, zoom up to 400%, flag keepers with **★ Picks (`P`)**, see persistent **`✓ JPG` / `✓ TIF`** export badges across sessions, apply recipes from `C1–CN`, **♥ Favorites**, Collections, or the 1,057-recipe Library, or render `.RAF` files on your connected camera's X-Processor — with single, **Selective Multi-Export**, and **Batch Export** in **JPEG** or lossless **16-bit TIFF**.
- **Direct USB-C Sync (`C1–CN`):** Read, compare, back up, and send custom recipe banks straight to your Fujifilm camera over USB-C with readback verification.
- **Collections & Shop Packs (`.fujipack`):** Build custom 4–7 slot collections by camera body, shooting style, or customer shop package. Add recipes from a 3-column real-photo picker, edit each slot independently, export/import `.fujipack` files across macOS and Windows, and load or send an entire collection in one click.
- **Photo → Recipe:** Drop an original Fujifilm JPEG, RAF, or HIF photo to read its exact in-camera settings and see whether it matches an existing catalog recipe — or drop any photo to find the closest color look and save a new custom recipe.
- **1,057 Community Recipes & Real Sample Photos:** Browse 1,057 deduplicated recipes including 850 entries with real photographs shot on Fujifilm cameras. Swipe horizontally on trackpad/mouse to flip multiple sample shots, or zoom in with pinch, double-click, or the full-screen Lightbox.
- **Universal Fujifilm Support:** Supports X-Trans IV, V, VI & GFX cameras (from X-Pro3 & X100V up to X100VI, X-T5, X-T6, X-E5, X-S20, X-M5, and GFX bodies), automatically adapting slot counts (`C1–C4`, `C1–C6`, `C1–C7`) and supported Film Simulations.
- **Zero-Lag Filter (`Clean / No-Lag Random`):** Optional filter keeps Grain Off and Clarity at `0` to prevent the ~1-second *"STORING…"* pause on X-Trans IV/V bodies.
- **Tactile Hardware Controls:** Rotary Custom Bank & Highlight/Shadow dials, 8-way Focus Lever joystick for White Balance Shift (`R / B`), knurled command thumbwheels, and haptic feedback.
- **Automatic Backups:** Archives your existing `C1–CN` banks (`.json`) and full camera settings (`.DAT`) to `~/Documents/FujiX100VStudio/Backups/` before sending changes.

---

## Supported Cameras

Works with Fujifilm X-Series & GFX bodies that support `USB RAW CONV. / BACKUP RESTORE` over USB-C (custom bank slots `C1–CN` are auto-detected on connection):

| Series / Sensor | Supported Models | Custom Slots | Film Sims |
| :--- | :--- | :---: | :---: |
| **X-Trans VI** | X-T6 | `C1–C7` | 21 |
| **X-Trans V** | X-E5, X-T50, X100VI, X-T5, X-H2, X-H2S | `C1–C7` | 20 |
| **X-Trans IV** | X-T30 III | `C1–C7` | 20 |
| **X-Trans IV** | X-M5 | `C1–C4` | 20 |
| **X-Trans IV** | X-S20 | `C1–C4` | 19 |
| **X-Trans IV** | X-T30 II, X-E4, X-T4 | `C1–C7` | 18 |
| **X-Trans IV** | X-S10 | `C1–C4` | 18 |
| **X-Trans IV** | **X100V** *(hardware-verified)*, X-Pro3 | `C1–C7` | 17 |
| **GFX** | GFX100RF, GFX100S II, GFX100 II | `C1–C7` | 20 |
| **GFX** | GFX50S II, GFX100S | `C1–C6` | 19 |

**Notes:**
- **Film Simulation Dial cameras (X-E5, X-T50, X-M5, X-T30 III, GFX100RF):** Recipes are sent to the camera's `C1–CN` Custom Settings banks (not `FS1–FS3`). Set the Film Simulation dial to **`C`** when shooting with your saved recipes.
- **Unlisted newer models:** Any Fujifilm camera supporting `USB RAW CONV. / BACKUP RESTORE` is handled via **Universal (Auto)** mode, which detects slot counts automatically.
- **Older bodies (X-Trans I / II / III such as X-T1, X-T2, X-T3, X100F, X-E3):** Direct USB recipe writing is not supported, though you can still browse all 1,057 recipes, build collections, and analyze photos in the app.
- **Community testing:** Directly hardware-verified on **X100V**; other X-Trans IV/V/VI & GFX models share the Fujifilm USB custom-bank protocol. If you notice any quirk on another body, please open an [Issue](https://github.com/outlawcode/fuji-recipe-bench/issues).

---

## Installation

1. Download **`Fuji-Recipe-Bench-2.6.0-Universal.dmg`** from the [Latest Release](https://github.com/outlawcode/fuji-recipe-bench/releases/latest).
2. Open the `.dmg` and drag **Fuji Recipe Bench.app** into **Applications** *(choose **Replace** if updating an older copy)*.
3. **First launch on macOS (Gatekeeper / bouncing Dock icon):** Because this independent release is not notarized with a paid Apple Developer ID yet, macOS may block the first launch:
   - Open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway** next to *Fuji Recipe Bench*.
   - If the app still bounces in the Dock without opening, run this one-line fix once in Terminal:
     ```zsh
     killall FujiRecipeBench 2>/dev/null; xattr -cr "/Applications/Fuji Recipe Bench.app" && codesign --force --deep --sign - "/Applications/Fuji Recipe Bench.app" && open "/Applications/Fuji Recipe Bench.app"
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

## Changelog

### v2.6.1 — In-App Auto-Updater Reliability Fix
- **Native Zero-Console Update Handoff (Windows):** Replaced the legacy helper batch script (`tasklist | find`) in **Update & Relaunch** with a direct native Win32 GUI helper using OS kernel synchronization (`WaitForSingleObject`) — eliminating background `cmd.exe` / `find.exe` hangs in Task Manager and launching `Setup.exe` / Portable updates cleanly.

### v2.6.0 — Darkroom Grid View, Zoom & Pan, Photo Picks ★, Export Badges & Favorite Recipes
- **Resizable & Persistent Darkroom Window:** Darkroom now opens in a dedicated resizable, expandable window — switching windows or closing Darkroom never wipes your loaded shoot folder, selections, or edits (plus one-click **Reopen Last Folder** across restarts).
- **Contact Sheet Grid View (`G`) & 400% Zoom / Pan:** Toggle between **Loupe + Filmstrip** and a multi-column **Grid View** (`S / M / L` thumbnail density) for large shoots, and pinch / `⌘`-scroll / double-click to zoom up to 400% and pan across both single photos and **Before / After** split comparisons.
- **Photo Picks (`★`), Persistent Export Checkmarks & Selective Multi-Export:** Flag keepers with `★ Pick` (`P`), filter by **★ Picks** or **Unexported**, see persistent **`✓ JPG` / `✓ TIF` / `✓ JPG·TIF`** checkmarks across sessions, and select specific shots (`⌘`-click, `⇧`-click, or checkboxes) for **Export Selected (N)…** or **Export ★ Picks…**.
- **Favorite Recipes (`♥ Favorites`):** Pin favorite recipes with `♥` across the Recipe Library, Collections picker, and Darkroom's new **`♥ Favorites`** Quick Apply tab.

### v2.5.1 — Recipe Library, Collections & Darkroom Pointer / Click Fix
- **Library & Picker Hover / Click Fix:** Fixed a macOS hit-testing bug where tall portrait sample photos in a card below extended their invisible hover/click bounds upward over the **Apply** (or **+ Add**) button of the card above, causing the card underneath to highlight and blocking clicks.
- **Full-Area Action Buttons:** Expanded the clickable area on Library **Apply** and Collections **+ Add** buttons cleanly across the entire button frame.

### v2.5.0 — Reference Look Color Match & Smart Camera EV Estimation
- **Darkroom Reference Look Match (`Pick Ref…`):** Pick any graded reference photo in Darkroom to transfer its exact darkness/exposure curve, contrast, and 3-zone split-tone color palette (Shadows / Midtones / Highlights) onto your `.RAF` or `.JPG` photos — with live **Match Strength** (`0–100%`), **Match Darkness & Contrast** toggle, and instant switching between **Ref Look (Exact)** and **Fuji Recipe Only** (works with JPEG, 16-bit TIFF, and Batch Export).
- **Upgraded Photo → Recipe (`⌘I`):** Analyzing graded non-EXIF photos now extracts calibrated `Dynamic Range`, `Highlight / Shadow`, full-range `WB / R / B`, and **Recommended Camera EV** (e.g. `-0.7 EV` for moody low-key looks), plus saves the perceptual Reference Look profile with your new recipe so Darkroom reproduces the exact look automatically.

### v2.4.3 — Recipe Import Accuracy Fix
- **Preserve Exact Library Settings:** Fixed a bug where the default-on **Clean / No-Lag Random** toggle overrode manually picked Library recipes and forced `Dynamic Range` back to `DR100` (along with Grain, Clarity, Sharpness, and NR). Manually selecting any recipe from the Library now keeps 100% of its exact original settings.
- **No-Lag Random Cleanup:** Removed the unintended `DR100` override from **Clean / No-Lag Random** (`DR200`/`DR400` does not cause shutter lag) and changed the toggle to off by default.

### v2.4.2 — 16-Bit TIFF Export, Backup File Picker & Deduplicated Library
- **Darkroom 16-Bit TIFF Export:** Export lossless **16-bit TIFF (LZW)** alongside JPEG in Darkroom Studio — for both single photos and **Batch Export**, preserving EXIF metadata.
- **Load Any Backup File (`⇧⌘O`):** Choose any saved `.json` camera backup file directly from the `•••` menu in **Custom Banks** or **Camera → Load Backup File into Workbench…** to restore slots back into the editor.
- **Bundled Deduplicated Catalog (`1,057` Recipes):** Bundles the freshly deduplicated 1,057-recipe catalog (850 real-photo recipes, 350+ restored full titles, zero duplicates).

### Catalog Update (Dec 26, 2026) — 1,057 Clean Unique Recipes & 2,039 Real Sample Photos
- **Curated Expansion + Full Deduplication:** Added verified real-photo recipes from **FilmSimRecipes**, **ShutterGroove / Ivan Yolo**, and **RossAndHisJPEGs**, recovered 350+ truncated recipe titles to their full names, and removed 240+ duplicates down to **1,057 unique recipes**.
- **Cleaner Photo → Recipe Color Index:** **850 real-photo recipes** (2,039 mirrored sample photos total) with promo banners and duplicate cross-post thumbnails removed.
- **Automatic Sync:** Delivered automatically to all macOS & Windows (`v2.3+`) installations on launch — no reinstall required.

### v2.4.1 — Stability Fix
- **Collections Crash Fix:** Fixed an unexpected crash when switching directly from a personal Collection to a Featured Starter Pack in **Collections (`⌘K`)**, and hardened slot-deletion confirmation handling.

### v2.4 — Darkroom Studio (RAW & JPEG) & Native Camera RAW Engine
- **Darkroom (`⌘E`):** Open an entire photo folder or single/multiple `.RAF`, `.JPG`, `.HIF`, or `.PNG` files with smart `RAW+JPG` pairing, bottom Filmstrip browsing (`All / RAW / JPEG`), and interactive **Before / After** split comparison.
- **Studio Color Engine (GPU 3D LUT):** Apply any of 1,034 recipes, Collections, or `C1–CN` slots to both RAW (`.RAF`) and JPEG photos with live Exposure EV, Film Simulation, WB & R/B Shift, Highlight/Shadow, Color, Color Chrome, FX Blue, Clarity, Sharpness, and Grain controls — plus save tuned looks back to `C1–CN` or your Library.
- **Native Camera RAW Engine (USB-C):** When a Fujifilm camera is connected in `USB RAW CONV. / BACKUP RESTORE` mode, render compatible `.RAF` files directly on the camera's own X-Processor for authentic in-camera JPEGs.
- **Single & Batch Export:** Export full-resolution JPEGs (preserving EXIF) for one photo or an entire folder at once.
- **Built-In App Updates:** Automatic update notifications with one-click download & relaunch, plus manual **Fuji Recipe Bench → Check for Updates…**.

### v2.3 — Collections, Photo → Recipe & Hosted Catalog
- **Collections & Shop Packs (`.fujipack` • `⌘K`):** Create camera-specific recipe packs with shop/author details, add recipes from a 3-column real-photo picker, see real-photo thumbnails on every collection slot, edit individual slots independently, export/import `.fujipack` files between macOS and Windows, and load or send an entire pack in one click.
- **Photo → Recipe (`⌘I`):** Drag and drop or select any Fujifilm JPEG, RAF, or HIF photo to extract its exact in-camera recipe and check for catalog matches — or drop any photo for visual color matching and saving a brand new recipe. Includes clear loading feedback during analysis.
- **Hosted Recipe Catalog & Fast Sample Photos:** Recipe database and 1,580 sample photos now sync reliably with automatic fallback and bundled starter Featured Packs.
- **Refined Top Bar & Safety Polish:** Moved **Library**, **Collections**, and **Photo → Recipe** to the top bar beside the camera selector, added confirmation dialogs before deleting collections or removing slots, fixed native save/open dialogs inside sheets, and expanded the built-in Help manual.

### v2.2 — Initial Universal macOS Release
- Direct USB-C custom bank sync (`C1–CN`) for 21 Fujifilm X-Series & GFX bodies with automatic backup and readback verification.
- 1,034 recipes with 632 real camera-shot sample photos, horizontal swipe, zoom Lightbox, and **Clean / No-Lag Random** filter.
- Tactile Fujifilm rotary dials, 8-way Focus Lever WB Shift joystick, knurled thumbwheels, and First-Run Camera Setup sheet.

---

## Safety & Privacy

- **Hardware-safe:** Only updates standard custom recipe settings (`C1–CN`). Never modifies camera firmware, shutter count, or system settings, and blocks writes if the camera is not in a valid USB mode.
- **Private:** Zero analytics, zero telemetry, zero cookies. Photos analyzed in **Photo → Recipe** stay on your Mac.

---

## Recipe & Photography Credits

All film simulation recipes and sample photographs remain the copyright of their respective creators and photographers, including:

- [Fuji X Weekly](https://fujixweekly.com) (Ritchie Roesch)
- [Film.Recipes](https://film.recipes) Community Archive
- [FilmSimRecipes](https://filmsimrecipes.com)
- [ShutterGroove / Ivan Yolo](https://www.shuttergroove.com)
- [RossAndHisJPEGs](https://www.rossandhisjpegs.com)
- OpenFuji & Fujifilm community contributors (Reggie Ballesteros, Mike Chudley, Ant Studio, and photographers worldwide)

For attribution updates or removal requests, please email `outlawcode@gmail.com`.

---

## Author & Copyright

Created by **outlawcode** (`outlawcode@gmail.com`).
Copyright © 2026 outlawcode. All rights reserved.

*Independent utility for Fujifilm X-Series & GFX photographers. Not affiliated with or endorsed by FUJIFILM Corporation.*

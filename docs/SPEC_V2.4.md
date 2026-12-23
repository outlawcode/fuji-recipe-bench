# Fuji Recipe Bench — v2.4 Cross-Platform Specification: Darkroom Studio & Native Camera RAW Engine (macOS & Windows)

> **Single Source of Truth** for implementing **v2.4 Darkroom (Phase 1 + Phase 2)** identically on **macOS (SwiftUI + CoreImage/Metal)** and **Windows (Rust + Tauri v2 + WebGL2/Rust + WPD COM)**.

---

## Overview: Dual-Engine Darkroom Architecture

The **Darkroom** sheet (top-bar button `Darkroom`, shortcut `⌘E` on macOS / `Ctrl+E` on Windows) allows photographers to open an entire **photo folder** or **single/multiple photos** (`.RAF`, `.JPG`, `.JPEG`, `.HIF`, `.HEIC`, `.PNG`), browse them on a bottom **Filmstrip**, apply any of the **1,034 catalog recipes**, **Collections (`.fujipack`)**, or current **`C1–CN` Workbench slots**, fine-tune every Fujifilm recipe parameter live with a **Before / After** interactive split slider, save tuned recipes back to `C1–CN` or the Library, and export single or **Batch Export** full-resolution JPEGs.

Two rendering engines work seamlessly side-by-side:
1. **Phase 1 — `Studio LUT` Engine (Software GPU 3D LUT):** Works on **both `.RAF` RAW and `.JPEG/.HIF/.PNG`** without a camera connected, rendering live preview at interactive framerates and exporting full-resolution JPEGs preserving EXIF metadata.
2. **Phase 2 — `Camera Native` Engine (Hardware Fujifilm X-Processor over USB-C PTP):** Enabled whenever a Fujifilm body is connected in **`USB RAW CONV. / BACKUP RESTORE`** mode and a compatible **`.RAF`** file is selected — uploads the `.RAF` to the camera's RAM conversion buffer, patches the `0xD185` profile with the recipe, triggers `0xD183`, and downloads the **100% authentic Fujifilm X-Processor JPEG**.

---

## Phase 1: Software Darkroom Studio Engine (`Studio LUT`)

### 1.1 Folder & File Ingestion
- Supported extensions: `.raf`, `.jpg`, `.jpeg`, `.hif`, `.heic`, `.png`.
- **Smart `RAW+JPG` Pairing**: When scanning a folder or multi-file selection, group files by lowercase path without extension. If both `DSCF0001.RAF` and `DSCF0001.JPG` exist, show one filmstrip entry pointing to the `.RAF` with badge `RAW+JPG` (`isRAW: true, hasPairedJPEG: true`).
- **RAF Camera Model Header**: Read bytes `28..59` (ASCII, NUL-terminated) from `.RAF` files starting with magic `"FUJIFILMCCD-RAW"` to display the body model (e.g. `X100V`) and warn cleanly if mismatched during Phase 2 Camera Native rendering.
- **RAW Decoding**:
  - **macOS**: `CIRAWFilter(imageURL:)` with `boostAmount = 0.82`, `boostShadowAmount = 0.0`, fallback to embedded JPEG preview (offset = BE `u32` at byte `84`, length = BE `u32` at byte `88`).
  - **Windows (Rust)**: Decode `.RAF` using `rawloader` / `rawler` (or `libraw`) in linear sRGB → gamma sRGB, with identical fallback to the embedded JPEG preview at byte `84`/`88` so every Fujifilm body (including brand-new X-T6 / X-E5) opens cleanly.

### 1.2 Exact Color Processing Pipeline (Shared Math Across macOS & Windows)
Apply stages in this exact order:

1. **Exposure Bias (`-2.0 .. +2.0 EV`)**: Multiply linear RGB by `2^exposureEV`.
2. **Dynamic Range / D-Range Priority**:
   - `DR100` = `1.00`, `DR200` = `0.91`, `DR400` = `0.82`; `D-Range Priority Weak/Auto` = `0.85` (+ shadow lift `0.08`), `Strong` = `0.72` (+ shadow lift `0.14`) highlight roll-off compression.
3. **White Balance Preset & Fujifilm R/B Shift (`-9 .. +9`)**:
   - Start with `(r, g, b) = (1.0, 1.0, 1.0)`.
   - Preset bias: `Shade (+0.045, 0, -0.040)`, `Daylight (+0.015, 0, -0.012)`, `Incandescent (-0.065, 0, +0.075)`, `Fluorescent 1 (0, -0.020, +0.025)`, `Fluorescent 2 (+0.015, -0.012, 0)`, `Fluorescent 3 (+0.030, 0, -0.022)`, `Kelvin`: `d = clamp((kelvin - 5500) / 2600, -1.16, 1.33)` → `r += 0.12*d`, `b -= 0.12*d`.
   - R/B Shift (`1.7%` per unit):
     - `redStep = wbRed * 0.017`, `blueStep = wbBlue * 0.017`
     - `r += redStep - blueStep * 0.25`
     - `g -= redStep * 0.30 + blueStep * 0.25`
     - `b += blueStep - redStep * 0.25`
   - Normalize by luminance `lum = 0.2126*r + 0.7152*g + 0.0722*b` and clamp `r,b ∈ [0.65, 1.45]`, `g ∈ [0.70, 1.35]`.
4. **33×33×33 3D LUT (`FilmSimulation` + `ColorChrome` + `ColorChromeFXBlue` + Mono WC/MG)**:
   - Smoothstep helper: `sCurve(x, a) = x*(1-a) + (x*x*(3 - 2*x))*a`.
   - **Monochrome / Acros**: Channel luminance weights (`R filter: 0.56/0.34/0.10`, `Ye filter: 0.40/0.48/0.12`, `G filter: 0.20/0.65/0.15`, `Std: 0.30/0.59/0.11`), `sCurve(y, isAcros ? 0.30 : 0.18)`. `Sepia`: `(1.10y+0.03, 0.96y+0.01, 0.78y)`. Mono WC/MG midtone tint `4*y*(1-y)` scaled by `0.014` per step.
   - **Color Film Simulations** (`shadowW = (1-lum)^2`, `highW = lum^1.8`):
     - `Provia`: `sCurve 0.12`, `sat 1.03`
     - `Velvia`: `sCurve 0.24`, `sat 1.26`, `g*1.02, b*1.03`
     - `Astia`: `sCurve 0.08`, `sat 1.08`, `r += 0.014*highW`, `b += 0.008*shadowW`
     - `PRO Neg. Hi`: `sCurve 0.16`, `sat 0.92`, `r += 0.008*highW`
     - `PRO Neg. Std`: `sCurve 0.04`, `sat 0.86`, `rgb = rgb*0.96 + 0.02`
     - `Classic Chrome`: `sCurve 0.22`, `sat 0.82`, blue excess shifts `+0.12*g / -0.08*b`, `r += 0.015*highW`, `b -= 0.010*highW`
     - `Classic Neg`: `sCurve 0.28`, `sat 0.92`, shadows `(-0.022, +0.010, +0.018)*shadowW`, highlights `(+0.026, +0.008, -0.024)*highW`
     - `Eterna`: matte lift `rgb*0.88 + (0.045, 0.048, 0.052)`, `sat 0.76`
     - `Eterna Bleach Bypass`: `sCurve 0.36`, `sat 0.42`, `b += 0.012*shadowW`
     - `Nostalgic Neg`: `sCurve 0.18`, `sat 0.96`, highlights `(+0.032, +0.012, -0.026)*highW`, `b += 0.014*shadowW`
     - `Reala Ace`: `sCurve 0.18`, `sat 0.97`, `g += 0.006*(1-highW)`
     - `Forte Chrome`: `sCurve 0.26`, `sat 1.12`, `r += 0.016*highW`, `b += 0.010*shadowW`
   - **Color Chrome Effect (`Weak 0.10 / Strong 0.20`)**: Deepens luminance `rgb *= 1 - strength * ((sat - 0.25)/0.75) * (1 - |maxRGB - 0.55|)` for `sat > 0.25`.
   - **Color Chrome FX Blue (`Weak 0.12 / Strong 0.24`)**: Deepens luminance `rgb *= 1 - strength * min(1, (b - max(r,g))*2.5) * sat` for blue-dominant pixels (`sat > 0.20`).
5. **Fujifilm Highlight (`-2..+4`) & Shadow (`-2..+4`) Tone Curve** (when `dRangePriority == Off`):
   - **Fujifilm sign convention**: Positive Shadow **deepens** shadows (`shShift = -shadow * 0.032`); Positive Highlight **brightens/hardens** highlights (`hiShift = +highlight * 0.028`).
   - 5-point cubic spline: `(0, max(0, shShift*0.25))`, `(0.25, 0.25 + shShift)`, `(0.50, 0.50 + (shShift+hiShift)*0.16)`, `(0.75, 0.75 + hiShift)`, `(1.0, min(1, 1 + min(0, hiShift*0.25)))`.
6. **Color / Saturation (`-4..+4`, color films only)**: `sat = max(0.45, 1.0 + color * 0.085)`.
7. **Clarity (`-5..+5`)**: Large-radius (`18px`) unsharp mask at `clarity * 0.11`.
8. **Sharpness (`-4..+4`)**: Luminance sharpen (`+`: `sharpness * 0.16`, radius `1.4px`; `-`: subtle blur `(-sharpness) * 0.28px`).
9. **Organic Film Grain**: Monochrome soft-light grain overlay (`Weak/Small: 0.065 @ 0.9x`, `Strong/Small: 0.135 @ 1.0x`, `Weak/Large: 0.080 @ 1.7x`, `Strong/Large: 0.165 @ 1.9x`).

---

## Phase 2: Hardware Camera Native RAW Engine (`Camera Native` over USB-C PTP)

Works over **macOS `ImageCaptureCore`** and **Windows `WPD COM`** using the exact same PTP commands in **`USB RAW CONV. / BACKUP RESTORE`** mode (`0xD16E == 6`).

### 2.1 PTP Opcodes & Properties
| Code | Name | Purpose |
|---|---|---|
| `0x1007` | `GetObjectHandles` | Params `[0xFFFFFFFF, 0x0000, 0x00000000]` — list object handles in camera buffer |
| `0x1008` | `GetObjectInfo` | Param `[handle]` — check `objectFormat` at LE `u16` offset `4` (`0x3801`=JPEG, `0x380D`=TIFF) |
| `0x1009` | `GetObject` | Param `[handle]` — download rendered full-resolution JPEG bytes |
| `0x100B` | `DeleteObject` | Param `[handle]` — **MUST delete** temporary output so camera never locks in `DeviceBusy (0x2019)` |
| `0x900C` | `FujiSendObjectInfo` | Params `[0, 0, 0]`, Data = PTP ObjectInfo (format `0xF802`, `compressedSize = raf.len()`, filename = `"FUP_FILE.dat"`) |
| `0x900D` | `FujiSendObject2` | Params `[]`, Data = raw `.RAF` bytes |
| `0xD185` | `FujiRawConvProfile` | `GetDevicePropValue` / `SetDevicePropValue` — 632-byte RAW conversion settings block |
| `0xD183` | `FujiStartRawConversion` | `SetDevicePropValue` with LE `u16` (`1` = full resolution JPEG, `0` = preview) |

### 2.2 Exact 7-Step Conversion Sequence
1. **Validate**: Verify `.RAF` starts with `"FUJIFILMCCD-RAW"` and camera USB mode `0xD16E == 6`.
2. **Clean Leftovers**: Call `GetObjectHandles`; for any object whose format is `0x3801` (JPEG) or `0x380D` (TIFF), call `DeleteObject(handle)`.
3. **Stage `.RAF` (Cache by path!)**:
   - If the same `.RAF` file is already staged on the connected camera, skip steps 3a–3c so recipe tweaks render in ~1 second!
   - 3a. `0x900C` with `ObjectInfo` (52-byte header: `storageID=0`, `format=0xF802`, `protection=0`, `compressedSize=raf.len()`, zeros to byte 52, then PTP UTF-16LE string `"FUP_FILE.dat"`, plus 3 zero bytes for empty CaptureDate/ModDate/Keywords).
   - 3b. `0x900D` with raw `.RAF` bytes.
   - 3c. `GetDevicePropValue(0xD185)` → returns `baseCameraProfile` (`601/605/625/629` bytes). If `0x2002` GeneralError, the `.RAF` is incompatible with this camera generation.
4. **Build 632-Byte `0xD185` Profile**:
   - Bytes `0..1`: LE `u16` `29` (`NUM_PARAMS`).
   - Bytes `2..512`: PTP UTF-16LE `IOPCode` string copied from `baseCameraProfile` (fallback `"FF159502"`), zero-padded to offset `0x201` (`513`).
   - If `baseCameraProfile.len()` is in `{601, 605, 625, 629}`, copy its 29 LE `i32` slots starting at `0x201` to preserve as-shot image size & lens optimization.
   - Patch recipe slots (`0x201 + idx * 4`, LE `i32`):
     - `[4]` `ExposureBias`: `round(exposureEV * 1000)` (if `|ev| > 0.01`)
     - `[5]` `DynamicRange`: `100` / `200` / `400`
     - `[6]` `WideDRange`: `dRangePriority.ptpCode`
     - `[7]` `FilmSimulation`: `film.rawValue` (`1..21`)
     - `[8]` `GrainEffect`: `grain.writePTPCode` (`1..5`)
     - `[9]` `ColorChromeEffect`: `colorChrome.ptpCode` (`1..3`)
     - `[10]` `WBShootCond`: **`2`** *(REQUIRED so camera applies slot `[11]` instead of keeping as-shot WB!)*
     - `[11]` `WhiteBalance`: `whiteBalance.ptpCode`
     - `[12]` `WBShiftR`: `wbRed` (`-9..+9`)
     - `[13]` `WBShiftB`: `wbBlue` (`-9..+9`)
     - `[14]` `WBColorTemp`: `wbKelvin` (when Kelvin)
     - `[15]` `HighlightTone`: `round(highlight * 10)`
     - `[16]` `ShadowTone`: `round(shadow * 10)`
     - `[17]` `Color`: `color * 10`
     - `[18]` `Sharpness`: `sharpness * 10`
     - `[19]` `NoiseReduction`: standard Fuji NR lookup (`-4: 0x8000` .. `+4: 0x5000`, `0: 0x2000`)
     - `[22]` `BlackImageTone`: `monoWarmCool * 10`
     - `[24]` `ColorChromeBlue`: `colorChromeFxBlue.ptpCode`
     - `[25]` `MonochromaticColorRG`: `monoMagentaGreen * 10`
     - `[26]` `Clarity`: `clarity * 10`
5. **Write Profile & Trigger**:
   - `SetDevicePropValue(0xD185, profile632)`.
   - Snapshot `beforeHandles = Set(GetObjectHandles())`.
   - `SetDevicePropValue(0xD183, LE u16(1))`.
6. **Poll & Download**:
   - Poll `GetObjectHandles()` every `60ms` (up to `30s`) until a handle not in `beforeHandles` appears.
   - `GetObject(newHandle)` → JPEG bytes.
7. **Cleanup (Mandatory)**:
   - `DeleteObject(newHandle)` immediately so subsequent conversions succeed without `DeviceBusy (0x2019)`.

---

## 3. Required Darkroom UI Parity (macOS & Windows)
- Top-bar button: **`Darkroom`** (`⌘E` / `Ctrl+E`) right next to `Photo → Recipe`.
- Actions: **`Open Folder…`**, **`Open Photo…`**, drag-and-drop folders or files, **Engine switcher (`Studio LUT` / `Camera RAW`)**, **`Before / After`** interactive split slider, **`Export…`** (native Save dialog), **`Batch (N)`** (native folder picker + live progress bar).
- Filmstrip with `All / RAW / JPG` filter, `RAW`/`JPG` badges, and edited indicator dot.
- Right inspector: Quick Apply from **`C1–CN`**, **`Collections`**, or **3-column real-photo `Library` picker**, live Fujifilm parameter sliders + `Reset`, and **`Send to C#`** / **`Save Recipe`** back to the main Workbench & Library.

---

## 4. Built-in In-App Auto-Updater (Shared Across macOS & Windows)

Both apps check for new releases automatically ~2 seconds after launch (silent if up-to-date or offline) plus via a manual **`Check for Updates…`** menu/button action.

### 4.1 Update Feed Contract (Zero Rate-Limit Primary + API Fallback)
- **Primary URL**: `https://outlawcode.github.io/fuji-recipe-bench/releases.json` (auto-synced by GitHub Actions on every release & every 4 hours).
- **Fallback URL**:
  - macOS: `https://api.github.com/repos/outlawcode/fuji-recipe-bench/releases/latest`
  - Windows: `https://api.github.com/repos/outlawcode/fuji-recipe-bench-windows/releases/latest`

```json
{
  "generatedAt": "2026-12-23T13:00:00Z",
  "mac": {
    "tag": "v2.4",
    "name": "Fuji Recipe Bench v2.4 (macOS Universal)",
    "notes": "## What's New ...",
    "publishedAt": "2026-12-23T12:31:48Z",
    "htmlUrl": "https://github.com/outlawcode/fuji-recipe-bench/releases/tag/v2.4",
    "assets": [
      { "name": "Fuji-Recipe-Bench-2.4-Universal.dmg", "size": 5448899, "url": "https://github.com/...", "sha256": "<hex>" }
    ]
  },
  "win": {
    "tag": "v2.4.0",
    "name": "Fuji Recipe Bench v2.4.0 (Windows)",
    "notes": "## What's New ...",
    "publishedAt": "2026-12-23T13:00:00Z",
    "htmlUrl": "https://github.com/outlawcode/fuji-recipe-bench-windows/releases/tag/v2.4.0",
    "assets": [
      { "name": "Fuji-Recipe-Bench-2.4.0-Windows-x64-Setup.exe", "size": 1600000, "url": "https://github.com/...", "sha256": "<hex>" }
    ]
  }
}
```

### 4.2 Behavior & Security Requirements
1. **SemVer Comparison**: Strip leading `v`, split on `.` (`"v2.4.1" > "2.4"`, `"v2.10" > "2.4"`). Ignore drafts/prereleases.
2. **Host Allowlist & SHA-256 Verification**: Only download installers from HTTPS `github.com` or `*.githubusercontent.com`. If `sha256` is present, verify downloaded file SHA-256 before executing/installing.
3. **UI**:
   - Show a compact gold **`UPDATE vX.Y`** pill in the bottom bar when a newer version is available (unless user clicked **`Skip vX.Y`**, persisted in app settings; manual `Check for Updates…` ignores the skip flag).
   - Update modal displays `currentVersion → latestVersion`, file size, release notes, live download progress bar, and actions: **`Update & Relaunch`** (macOS: mount verified `.dmg`, verify `codesign`, swap `/Applications/Fuji Recipe Bench.app` & relaunch; Windows: download `Setup.exe` to `%TEMP%`, verify SHA-256, launch installer & exit app), **`Release Page`**, **`Skip`**, **`Later`**.


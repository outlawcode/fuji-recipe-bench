# Fuji Recipe Bench — v2.3 Cross-Platform Specification (macOS & Windows)

> **Single Source of Truth** for implementing v2.3 features identically on **macOS (SwiftUI)** and **Windows (Rust + Tauri v2)**.
> Both apps MUST share the exact Cloudflare R2 endpoints, `.fujipack` JSON schema, EXIF MakerNotes mapping, 22-float visual color signature math, and weighted recipe matcher formula below so collections and analysis results are 100% interchangeable between macOS and Windows.

---

## 1. Self-Hosted Cloudflare R2 Catalog & 3-Tier Fallback

### Public R2 Endpoints (CORS `GET`/`HEAD` enabled)
Base URL: `https://pub-4dee418d4f2a45289695919e9e55c893.r2.dev`

| Resource | URL | Cache Policy |
|---|---|---|
| Manifest | `https://pub-4dee418d4f2a45289695919e9e55c893.r2.dev/catalog/manifest.json` | 5 min |
| Recipes Catalog (1,034) | `https://pub-4dee418d4f2a45289695919e9e55c893.r2.dev/catalog/recipes.json` | 5 min (SHA-256 verified) |
| Visual Color Index (632) | `https://pub-4dee418d4f2a45289695919e9e55c893.r2.dev/catalog/color_index.json` | 5 min (SHA-256 verified) |
| Featured Packs | `https://pub-4dee418d4f2a45289695919e9e55c893.r2.dev/catalog/featured_packs.json` | 5 min (SHA-256 verified) |
| Sample Thumbnails (`640px`) | `https://pub-4dee418d4f2a45289695919e9e55c893.r2.dev/images/thumb/{sha1_16}.jpg` | Immutable 1 year |
| Sample Full Res (`1400px`) | `https://pub-4dee418d4f2a45289695919e9e55c893.r2.dev/images/full/{sha1_16}.jpg` | Immutable 1 year |

### `manifest.json` Schema
```json
{
  "schemaVersion": 1,
  "catalogVersion": "2026.12.23.1",
  "generatedAt": "2026-12-23T11:00:00Z",
  "r2BaseUrl": "https://pub-4dee418d4f2a45289695919e9e55c893.r2.dev",
  "recipeCount": 1034,
  "mirroredPhotoCount": 1580,
  "colorIndexedRecipes": 632,
  "recipesUrl": ".../catalog/recipes.json",
  "recipesSha256": "<hex>",
  "colorIndexUrl": ".../catalog/color_index.json",
  "colorIndexSha256": "<hex>",
  "featuredPacksUrl": ".../catalog/featured_packs.json",
  "featuredPacksSha256": "<hex>"
}
```

### `CuratedRecipe` Additional Fields (Backward Compatible)
Every item in `recipes.json` retains `sampleImageURL` and `sampleImageURLs` (original author URLs) for backward compatibility, and adds optional:
- `r2ThumbURLs?: string[]` — preferred URLs for Recipe Library contact-sheet grid (`640px`).
- `r2FullURLs?: string[]` — preferred URLs for Viewfinder & Zoom Lightbox (`1400px`).

### 3-Tier Fallback Rules (Never Block Startup / Never Break v2.2)
1. **Instant Startup (0ms, offline-safe)**:
   - Load `local_cached_catalog/recipes.json` (if present and valid JSON) → else load bundled `recipes_db.json` inside the app.
   - Same for `color_index.json` and `featured_packs.json`.
2. **Silent Background Sync**:
   - Fetch `manifest.json` with a **5-second timeout**.
   - Compare `catalogVersion` against locally cached version. Only download `recipes.json`, `color_index.json`, `featured_packs.json` when `catalogVersion` differs.
   - Verify SHA-256 before atomically replacing local cache files.
   - If offline, timed out, or invalid → silently keep local cache / bundled data.
3. **Resilient Image Loading**:
   - **Grid cards**: try `r2ThumbURLs[i]` first → on error/404 automatically fall back to `sampleImageURLs[i]`.
   - **Viewfinder / Lightbox**: try `r2FullURLs[i]` first → on error/404 automatically fall back to `sampleImageURLs[i]`.
   - Cache downloaded images on disk (`Caches/FujiRecipeBench/Photos`) so repeat views are 100% offline.
   - Keep full Recipe & Photography Credits in Help/About linking original authors.

---

## 2. Collections / Shop Mode (`.fujipack` Format)

Designed for **camera shops** (1-click install curated recipe packs onto customer cameras) and **photographers** (multiple themed 4/6/7-slot banks).

### `.fujipack` JSON Schema (`schemaVersion: 1`)
File extension: `.fujipack` (UTF-8 JSON). Storage folder:
- macOS: `~/Documents/FujiX100VStudio/Collections/{id}.fujipack`
- Windows: `%USERPROFILE%\Documents\FujiRecipeBench\Collections\{id}.fujipack`

```json
{
  "schemaVersion": 1,
  "id": "uuid-or-slug",
  "name": "Everyday & Travel (7 Slots)",
  "author": "Outlaw Camera Shop",
  "shopName": "Outlaw Camera Shop",
  "description": "Balanced 7-recipe starter pack for street, daylight, night & B&W.",
  "contact": "https://outlawcode.github.io/fuji-recipe-bench/",
  "targetCameraId": "X100VI",
  "slotCount": 7,
  "tags": ["Shop", "Street", "Travel"],
  "updatedAt": "2026-12-23T11:00:00Z",
  "slots": [
    {
      "slotIndex": 1,
      "customName": "PORTRA 400",
      "sourceRecipeId": "Kodak Portra 400 v2_11_2_-5",
      "sourceRecipeName": "Kodak Portra 400 v2",
      "notes": "Great for sunny skin tones",
      "sampleImageURLs": ["https://pub-4dee418d4f2a45289695919e9e55c893.r2.dev/images/full/...jpg"],
      "settings": {
        "film": 11,
        "dynamicRange": "DR400",
        "dRangePriority": "Off",
        "grain": "Off",
        "colorChrome": "Strong",
        "colorChromeFxBlue": "Off",
        "whiteBalance": "Daylight",
        "wbKelvin": 5500,
        "wbRed": 2,
        "wbBlue": -5,
        "highlight": -1.0,
        "shadow": -1.0,
        "color": 2,
        "monoWarmCool": 0,
        "monoMagentaGreen": 0,
        "sharpness": 1,
        "highIsoNr": -4,
        "clarity": 0
      }
    }
  ]
}
```

### Canonical `targetCameraId` Values
`"X-T6"`, `"X-T30 III"`, `"X-E5"`, `"GFX100RF"`, `"X-M5"`, `"GFX100S II"`, `"X-T50"`, `"X100VI"`, `"GFX100 II"`, `"X-S20"`, `"X-T5"`, `"X-H2"`, `"X-H2S"`, `"GFX50S II"`, `"X-T30 II"`, `"X-E4"`, `"GFX100S"`, `"X-S10"`, `"X-T4"`, `"X100V"`, `"X-Pro3"`, `"UNIVERSAL"`.

### Required Collection Behaviors
1. **Create / Edit / Delete Collection**:
   - Fields: Name, Shop / Author Name, Target Camera Body (auto-sets `slotCount`: 4 / 6 / 7), Description, Contact/URL, Tags.
   - Changing Target Camera Body adapts `slotCount` and clamps unsupported Film Simulations with a clear notice.
   - **Delete Confirmation Required**: Every destructive delete action (deleting a collection or removing a recipe slot from a collection) MUST display a confirmation modal naming the item before deleting.
2. **Independent Slot Editing (Clone-on-Add)**:
   - Adding a recipe from the Library, current Workbench slot, or Photo Analyzer creates an **independent copy** inside the collection.
   - Users can edit `customName`, `notes`, and every `RecipeSettings` parameter (Film Sim, DR, Grain, Color Chrome, FX Blue, WB, R/B Shift, Highlight, Shadow, Color, Sharpness, High ISO NR, Clarity) directly inside the collection without mutating the library recipe.
   - Users can reorder slots (`Move Up / Move Down`) or replace/remove any slot.
3. **1-Click Load to Workbench & Camera Compatibility Guard**:
   - Clicking **"Load Collection to Workbench"** loads all `slots` into `C1–CN` on the main Workbench.
   - If the currently connected camera has fewer slots (e.g. X-S20 = 4 slots while pack has 7) or fewer Film Simulations (e.g. X100V lacks Reala Ace / Nostalgic Neg), show a clear **Compatibility Notice** summarizing which slots will be trimmed/mapped before writing.
4. **Export / Import `.fujipack`**:
   - Export any collection as `{slug}.fujipack` JSON file; import any `.fujipack` created on macOS or Windows.
   - Also ship/sync the R2 **Featured Packs** (`featured_packs.json`) as one-click starter templates ("Duplicate to My Collections" or "Load").

---

## 3. Photo-to-Recipe Analyzer (Upload Photo → Match or Create New)

Supports **JPEG**, **JPG**, **RAF** (Fujifilm RAW), **HIF** / **HEIC**, and **PNG**.

### Tier 1 — Native Fujifilm MakerNotes Parser (Exact, Offline)
Parse EXIF IFD (`0x8769`) → MakerNote (`0x927C`). Fujifilm MakerNotes start with ASCII header `"FUJIFILM"` (8 bytes) followed by a **little-endian uint32** offset (`0x0000000C`) to the Fuji IFD relative to the start of the `"FUJIFILM"` header.
(For `.RAF` files: locate embedded JPEG preview starting at `FF D8 FF` — offset stored at big-endian uint32 byte `84` of the RAF header — and read EXIF APP1 `FF E1` from that embedded JPEG!)

#### Fujifilm MakerNotes Tag Decoding Table
| Tag ID | Name | Mapping to `RecipeSettings` |
|---|---|---|
| `0x1401` | `FilmMode` | `0x000`→Provia(1), `0x100`→Studio/Astia(3), `0x110`→Astia(3), `0x120`→Astia(3), `0x200`→Velvia(2), `0x400`→Velvia(2), `0x500`→PRO Neg. Std(5), `0x501`→PRO Neg. Hi(4), `0x600`→Classic Chrome(11), `0x700`→Eterna(16), `0x800`→Classic Neg(17), `0x900`→Eterna Bleach Bypass(18), `0xA00`→Nostalgic Neg(19), `0xB00`→Reala Ace(20) |
| `0x1003` | `Saturation` | Also encodes Monochrome/Acros! `0x300`→Mono(6), `0x301`→Mono+R(8), `0x302`→Mono+Ye(7), `0x303`→Mono+G(9), `0x310`→Sepia(10), `0x500`→Acros(12), `0x501`→Acros+R(14), `0x502`→Acros+Ye(13), `0x503`→Acros+G(15). Color values: `0x000`→0, `0x080`→+1, `0x100`→+2, `0x0C0`→+3, `0x0E0`→+4, `0x180`→-1, `0x200`→-2, `0x400`→-2, `0x4C0`→-3, `0x4E0`→-4 |
| `0x1001` | `Sharpness` | `0x0`→-4, `0x1`→-3, `0x2`→-2, `0x3`→0, `0x4`→+2, `0x5`→+3, `0x6`→+4, `0x82`→-1, `0x84`→+1 |
| `0x100E` | `NoiseReduction` | `0x000`→0, `0x100`→+2, `0x180`→+1, `0x1C0`→+3, `0x1E0`→+4, `0x200`→-2, `0x280`→-1, `0x2C0`→-3, `0x2E0`→-4 |
| `0x1041` | `HighlightTone` | Signed `int32`: Fuji stores `-(val * 16)` (e.g., `-64`→+4.0, `-48`→+3.0, `-32`→+2.0, `-24`→+1.5, `-16`→+1.0, `-8`→+0.5, `0`→0, `+8`→-0.5, `+16`→-1.0, `+24`→-1.5, `+32`→-2.0) |
| `0x1040` | `ShadowTone` | Signed `int32`: same formula `-(raw / 16.0)` clamped to `[-2.0, +4.0]` |
| `0x100F` | `Clarity` | Signed `int32`: `raw / 1000` clamped to `[-5, +5]` |
| `0x1047` | `GrainEffectRoughness` | `0`→Off, `32`→Weak, `64`→Strong |
| `0x104C` | `GrainEffectSize` | `0`→Off, `16`→Small, `32`→Large (combine with `0x1047` → `GrainSetting`) |
| `0x1048` | `ColorChromeEffect` | `0`→Off, `32`→Weak, `64`→Strong |
| `0x104E` | `ColorChromeFXBlue` | `0`→Off, `32`→Weak, `64`→Strong |
| `0x1400` | `DynamicRange` | `1`→Standard (`DR100`), `3`→Wide (read `0x1403` `DevelopmentDynamicRange`: `100`/`200`/`400`) |
| `0x1402` | `DynamicRangeSetting` | `0x0000`→Auto, `0x0001`→Manual (`DR100`), `0x0100`→`DR100`, `0x0200`→`DR200`, `0x0400`→`DR400`, `0x8000`→Auto |
| `0x1443` | `DRangePriority` | `0`→Auto, `1`→Fixed (`0x1444`: `1`→Weak, `2`→Strong) |
| `0x1002` | `WhiteBalance` | `0x000`→Auto, `0x001`→Auto White Priority, `0x002`→Auto Ambience Priority, `0x100`→Daylight, `0x200`→Shade, `0x300`→Fluorescent 1, `0x301`→Fluorescent 2, `0x302`→Fluorescent 3, `0x400`→Incandescent, `0x500`→Underwater, `0xF00`→Custom 1, `0xF01`→Custom 2, `0xF02`→Custom 3, `0xF03`→Kelvin (`0x1005` `ColorTemperature`) |
| `0x100A` | `WhiteBalanceFineTune` | 2 signed `int32` values `[redRaw, blueRaw]`: divide each by `20` (e.g. `40` → `R+2`, `-100` → `B-5`), clamp `[-9, +9]` |

### Tier 2 — Offline Visual Color Signature (When EXIF Is Stripped)
When no Fujifilm MakerNotes are found (e.g. Instagram/Facebook/Web image), compute the **22-float Color Signature** (identical to `build_r2_catalog.py`):
1. Resize image to `96×96` sRGB.
2. Compute:
   - `[0]` `meanL` (`0.2126 R + 0.7152 G + 0.0722 B`, `0..1`)
   - `[1]` `contrast` (`p90(L) - p10(L)`, `0..1`)
   - `[2]` `warmth` (`meanR - meanB`)
   - `[3]` `tint` (`meanG - 0.5*(meanR + meanB)`)
   - `[4..5]` `shadowWarmth`, `shadowTint` (bottom 25% darkest pixels)
   - `[6..7]` `highWarmth`, `highTint` (top 25% brightest pixels)
   - `[8]` `meanSat` (mean HSV saturation `0..1`)
   - `[9]` `grainScore` (mean `|px - avg4neighbors|` on midtone `40..215` of `128×128` grayscale divided by `18.0`, clamped `0..1`)
   - `[10..21]` `hueHist12` (12-bin 30° HSV hue histogram weighted by saturation, normalized to sum=1)
3. Compare against `color_index.json` using weighted Euclidean distance:
   - Weights: `[1.0, 2.2, 4.5, 4.0, 3.0, 2.5, 3.0, 2.5, 3.5, 1.5, 1.2×12]`
   - If input `meanSat < 0.06` (monochrome photo), penalize non-monochrome candidates by `+2.0`; if color photo (`meanSat >= 0.09`), penalize monochrome candidates by `+2.0`.
   - Convert distance `d` to similarity percentage: `score = max(0, min(99, round(100 * exp(-d * 1.15))))`.
4. Synthesize an editable **Estimated Recipe** starting from the #1 closest recipe, gently adjusting WB Shift (`R/B`) and Highlight/Shadow toward the uploaded photo's warmth/contrast, and clearly badge the UI as **`VISUAL ESTIMATE (NO FUJIFILM EXIF)`**.

### Weighted Parameter Recipe Matcher (Used for Tier 1 Exact EXIF)
Compare extracted `RecipeSettings` `A` against every recipe `B` in the catalog (`0–100` score):
- **Film Simulation (`35 pts`)**: Exact match = `35`; same family (e.g. Acros/Acros+Ye or Classic Chrome/Nostalgic Neg) = `12`; else `0`.
- **White Balance (`25 pts`)**:
  - Mode match = `10 pts` (Auto variants together = `7 pts`; Kelvin within ±300K = `8 pts`).
  - Red shift: `7.5 * max(0, 1 - |rA - rB| / 5.0)`
  - Blue shift: `7.5 * max(0, 1 - |bA - bB| / 5.0)`
- **Tone (`15 pts`)**:
  - Highlight: `7.5 * max(0, 1 - |hA - hB| / 3.0)`
  - Shadow: `7.5 * max(0, 1 - |sA - sB| / 3.0)`
- **Color (`10 pts`)**: `10 * max(0, 1 - |cA - cB| / 4.0)` (if monochrome, compare `monoWarmCool`/`monoMagentaGreen` instead).
- **DR + Color Chrome (`10 pts`)**: DR match = `4 pts`, Color Chrome = `3 pts`, Color Chrome FX Blue = `3 pts`.
- **Detail (`5 pts`)**: Grain = `1.5`, Clarity = `1.5`, Sharpness = `1.0`, High ISO NR = `1.0`.

#### Classification Thresholds
- **`>= 92%`**: **Matched Existing Recipe** — highlight the matching catalog recipe, show exact parameter diff pills (if < 100%), allow 1-click Apply to Slot or Add to Collection.
- **`70% – 91%`**: **Close Match** — list Top 3 similar recipes AND allow 1-click **Save as New Recipe** using the photo's exact settings.
- **`< 70%`**: **Unique / New Recipe** — prompt to name & save directly to a Slot, User Library, or Collection.

<div align="center">
  <img src="play-store-assets/feature-graphic-1024x500.png" alt="MWP Horizon Feature Banner" width="720" />
  <h1>MWP Horizon</h1>
  <p><b>Real-time astronomical and live weather wallpaper engine synced across Android and Windows 11.</b></p>

  <p>
    <img src="https://img.shields.io/badge/Version-1.0.0-00c853?style=flat-square" alt="Version 1.0.0" />
    <img src="https://img.shields.io/badge/Android-Kotlin_Native_SDK_37-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android Kotlin" />
    <img src="https://img.shields.io/badge/Windows_11-Lively_Wallpaper-0078D4?style=flat-square&logo=windows11&logoColor=white" alt="Windows 11 Lively" />
    <img src="https://img.shields.io/badge/TypeScript-5.7-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript 5.7" />
    <img src="https://img.shields.io/badge/Vite-6.2-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite 6.2" />
    <img src="https://img.shields.io/badge/Supabase-Cloud_Sync-3ECF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase" />
  </p>

  <p>
    <b>Core Capabilities:</b> Exact Sun &amp; Moon Astronomy | Live Weather FX | Super AMOLED <code>#000000</code> Support | Adaptive 30/60/120 FPS | Cross-Device Cloud Sync
  </p>
</div>

---

## Quick Navigation

- [About MWP Horizon](#about-mwp-horizon)
- [Platform Availability](#platform-availability)
- [Curated Themes](#curated-themes)
- [Key Features](#key-features)
- [System Architecture &amp; Tech Stack](#system-architecture--tech-stack)
- [Repository Structure](#repository-structure)
- [Development &amp; Build](#development--build)
- [Author &amp; Support](#author--support)

---

## About MWP Horizon

**MWP Horizon** (`com.milanwebportal.horizon`) is a cross-platform live wallpaper engine that renders real-time solar arcs, lunar phases, atmospheric lighting, and live weather conditions across both **Android** (native Kotlin `WallpaperService`) and **Windows 11** (TypeScript Canvas engine packaged for **Lively Wallpaper**).

Both platforms share a unified theme catalog, over-the-air (OTA) JSON theme descriptors, and **Supabase** real-time cloud sync so your city, weather state, and active landscape stay synchronized automatically between phone and PC.

---

## Platform Availability

| Platform | Version | Implementation |
| :--- | :---: | :--- |
| **Android (Home &amp; Lock Screen)** | `v1.0.0` (`versionCode: 1`) | Native Kotlin `WallpaperService` (`minSdk 29`, `targetSdk 37`), hardware-accelerated Canvas, adaptive `30/60/120 FPS`, `0%` background rendering when screen is off or occluded |
| **Windows 11 Desktop** | `v1.0.0` | TypeScript + Vite 6 bundle integrated with **Lively Wallpaper** (`LivelyInfo.json` &amp; `LivelyProperties.json` bridge) |
| **Cloud Sync &amp; OTA Backend** | Live | Supabase Realtime + Deno Edge Functions (`horizon-auth`, `horizon-weather-push`) |

---

## Curated Themes

| Theme ID | Landscape | Highlights |
| :--- | :--- | :--- |
| `coastal-lighthouse` | **Coastal Lighthouse** | Dynamic ocean reflections, rotating lighthouse beam, coastal weather particles |
| `amoled-horizon` | **AMOLED Horizon** | True `#000000` deep blacks optimized for Super AMOLED battery savings |
| `alpine-valley` | **Alpine Valley** | Layered mountain ridges, valley mist, snow and alpine twilight palettes |
| `arctic-fjord` | **Arctic Fjord** | Polar twilight sky, shimmering fjord reflections, aurora borealis shader pass |
| `winter-twilight` | **Winter Twilight** | Deep winter dusk gradients, crisp snow drift, frost atmosphere |
| `mediterranean-cliffs` | **Mediterranean Cliffs** | Warm golden-hour coastal cliffs, clear night skies, post-rain rainbows |

---

## Key Features

- **Real-Time Astronomical Engine**: Computes exact sun altitude and azimuth, smooth solar arc transitions (dawn, golden hour, midday, dusk, astronomical twilight), accurate moon phases, twinkling starfields, and northern lights (`astronomy.ts` / `AstronomyEngine.kt`).
- **Live Weather Rendering**: Renders wind-slanted rain, snow, sleet, valley fog and mist, distant storm lightning flashes, post-rain rainbows, dynamic cloud layers, and optical water reflections (`effects.ts` / `EffectsRenderer.kt`).
- **Battery-First Native Android Architecture**: Zero background CPU/GPU rendering when the screen is off or covered by an app, cached static landscape layers (`LayerCacheManager.kt`), adaptive refresh rate (`30/60/120 FPS`), and true `#000000` AMOLED dark modes.
- **Cross-Device Cloud Sync**: PIN-protected pairing via PBKDF2-hashed Supabase Edge Function (`horizon-auth`) keeps active city, live weather state, theme selection, and toggles synced between Android and Windows 11 in real time.
- **OTA Theme Pipeline**: Theme metadata and WebP artwork export cleanly into `public/themes/` and sync automatically into Android `src/main/assets/themes` at Gradle `preBuild` time (`export-ota-themes.ts` + `seed-ota-themes.sql`).
- **Localization &amp; Controls**: Built-in multi-language UI (`localization.ts` / `HorizonLocalization.kt`), HUD corner customization, and native Lively Wallpaper property bindings (`livelyBridge.ts`).

---

## System Architecture &amp; Tech Stack

- **Web &amp; Lively Engine**: TypeScript `5.7`, Vite `6.2`, HTML5 2D Canvas with offscreen layer caching (`layerCache.ts`, `atmosphereSprites.ts`).
- **Android Native App**: Kotlin, Android `WallpaperService`, Gradle Kotlin DSL (`compileSdk 37`, R8 minification and resource shrinking enabled for release builds).
- **Backend &amp; Sync**: `@supabase/supabase-js`, Supabase Realtime channels, Deno Edge Functions (`horizon-auth`, `horizon-weather-push`).
- **Static Assets**: Pre-rendered 1080p desktop wallpapers (`pc-wallpapers/`, `static-wallpapers/`) and Play Console store graphics (`play-store-assets/`).

---

## Repository Structure

```text
MWP-Horizon/
├── android/                  # Native Kotlin Android app & WallpaperService
│   └── app/src/main/java/com/milanwebportal/horizon/
│       ├── data/             # Location helper & Supabase/weather repository
│       ├── engine/           # Astronomy, color, effects, sprites, layer cache, renderer
│       ├── model/            # Shared Kotlin data models
│       ├── ui/               # Custom views & localization
│       └── wallpaper/        # Native Android WallpaperService
├── src/                      # TypeScript live wallpaper engine (Windows Lively & Web)
│   ├── engine/               # Astronomy, weather, color, effects, renderer, layer cache
│   ├── sync/                 # Supabase Realtime sync client
│   ├── themes/               # 6 landscape theme definitions
│   ├── types/                # State & theme TypeScript interfaces
│   └── ui/                   # Control panel, HUD, Lively bridge, localization
├── public/                   # Lively manifests & exported OTA theme JSON/WebP assets
├── scripts/                  # Theme exporter, Lively library sync & seed SQL generator
├── supabase/                 # Edge Functions (horizon-auth, horizon-weather-push) & SQL seed
├── pc-wallpapers/            # 1920x1080 PNG desktop wallpapers for all 6 themes
├── static-wallpapers/        # 1080p JPG static wallpapers
└── play-store-assets/        # Store listing, screenshots, icons & privacy policy
```

---

## Development &amp; Build

### Web Preview &amp; Windows 11 Lively Package

```bash
npm install
npm run dev          # Local preview on http://localhost:5173
npm run typecheck    # TypeScript strict check (tsc --noEmit)
npm run build        # Export OTA themes, typecheck, Vite build, pack Lively ZIP & sync
```

### Android Release Build

Create `android/keystore/keystore.properties` locally (ignored by Git) with your upload keystore credentials, then run:

```bash
cd android
./gradlew assembleRelease   # Builds signed APK
./gradlew bundleRelease     # Builds Play Store AAB
```

---

## The Story &amp; Support

Hi! I am Milan Petkovski, a 20-year-old software engineering student and web developer from Belgrade, Serbia. I built **MWP Horizon** to bring real-time astronomical precision, live weather atmosphere, and battery-friendly Super AMOLED landscapes seamlessly to both Android and Windows 11.

If you appreciate this engine and want to support ongoing development and cloud infrastructure:

- [Support via PayPal](https://paypal.me/milanwebportal)

---

## Author &amp; Support

- **Author:** Milan Petkovski ([Milan Web Portal](https://milanwebportal.com))
- **Privacy Policy:** [milanwebportal.com/horizon-privacy](https://milanwebportal.com/horizon-privacy)
- **Contact:** [contact@milanwebportal.com](mailto:contact@milanwebportal.com)
- **GitHub:** [github.com/milan-petkovski](https://github.com/milan-petkovski)
- **Support:** [Support via PayPal](https://paypal.me/milanwebportal)

---

<p align="center">Designed and Engineered by <b>Milan Web Portal</b></p>

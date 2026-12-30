<div align="center">

# 🌌 KinotiX — Next-Gen Android Wallpaper Engine

[![Google Play](https://img.shields.io/badge/Google_Play-Install_KinotiX-34A853?style=for-the-badge&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.kinotix.app)
Current Android release: see the Google Play listing above. Release history in this repo: [CHANGELOG.md](CHANGELOG.md).
[![Min Android SDK](https://img.shields.io/badge/Android-7.0%2B%20%28API%2024%2B%29-green?style=for-the-badge&logo=android)](https://developer.android.com)
[![Kotlin](https://img.shields.io/badge/Language-Kotlin%202.0-purple?style=for-the-badge&logo=kotlin)](https://kotlinlang.org)
[![License](https://img.shields.io/badge/License-MIT-orange?style=for-the-badge)](LICENSE)

**KinotiX** is an Android wallpaper app with 3D parallax live wallpapers, interactive fluid simulations, video loop wallpapers and a live camera background. This repository holds the official KinotiX website, wallpaper catalog, share pages, screenshots and support documents. The Android app source code is not published in this repository. Install the app from Google Play using the badge above.

[🌐 Official Website](https://tcode-motion.github.io/kinotix/) • [📱 Google Play Store](https://play.google.com/store/apps/details?id=com.kinotix.app) • [📖 Documentation](https://tcode-motion.github.io/kinotix/features.html) • [❓ FAQ](https://tcode-motion.github.io/kinotix/faq.html)

---

### 📱 Official Google Play Store Screenshots
<p align="center">
  <img src="docs/assets/screenshots/play_screenshot_1.png" width="180" alt="Interactive Fluid Dynamics - Touch &amp; Swipe Reactive 4K Motion" />
  <img src="docs/assets/screenshots/play_screenshot_2.png" width="180" alt="Ultra HD 4K Wallpapers - Pristine Visuals &amp; Dark Aesthetic Art" />
  <img src="docs/assets/screenshots/play_screenshot_3.png" width="180" alt="3D Parallax Effect - Motion Depth for Your Home Screen" />
  <img src="docs/assets/screenshots/play_screenshot_4.png" width="180" alt="Live Camera Wallpaper - Real-Time See-Through Screen" />
</p>
<p align="center">
  <img src="docs/assets/screenshots/play_screenshot_5.png" width="180" alt="Curated 4K Collections - Anime, Nature, Space &amp; Aesthetic Themes" />
  <img src="docs/assets/screenshots/play_screenshot_6.png" width="180" alt="Custom Fluid Simulations - Tune Colors, Physics, and Advanced Effects" />
  <img src="docs/assets/screenshots/play_screenshot_7.png" width="180" alt="Dynamic Live Wallpapers - Smooth Motion Loops &amp; Glowing Particle Effects" />
  <img src="docs/assets/screenshots/play_screenshot_8.png" width="180" alt="Intuitive &amp; Lightweight - Instant Setup &amp; Battery Friendly" />
</p>

</div>

---

## 🔥 Key Technical Highlights

### 1. 🌀 4 Native Live Wallpaper Engines
- **3D Parallax Gyro Engine** (`LiveWallpaperService.kt`): Multi-layer depth rendering powered by Android hardware rotation sensors.
- **OpenGL ES Fluid Engine** (`FluidWallpaperService.kt`): Real-time C++ Navier-Stokes fluid velocity and particle dynamics simulation.
- **Video Loop MP4 Engine** (`VideoWallpaperService.kt`): High-bitrate video streaming backed by a 32KB buffer disk cache.
- **Live Camera Transparent Background** (`CameraWallpaperService.kt`): Real-time camera preview background via `FOREGROUND_SERVICE_CAMERA`.

### 2. 🧠 Smart 6-Signal AI Recommendation Engine
Personalizes every feed using a 6-tier weighted scoring matrix:
1. **Favorites Signal (w=3.0)**: Matches user's bookmarked artwork tags and styles.
2. **Search History Signal (w=2.5)**: Evaluates frequency-weighted keyword queries.
3. **Download & Apply Signal (w=2.0)**: Extracts metadata from wallpapers saved to gallery.
4. **Recently Viewed Signal (w=2.0)**: Tracks Room DB history.
5. **Onboarding Preference Signal (w=1.5)**: Dynamic category choices from first launch.
6. **Popularity & Recency Signal (w=1.0)**: Normalized engagement scores.

### 3. ⚡ Fast 2ms WebP & Deduplication Pipeline
- **2ms WebP Caching**: Converts high-res raw images into lightweight 20KB WebP thumbnails via `wsrv.nl` CDN, backed by Coil 3 1GB disk cache and 45% RAM memory pool.
- **0.001ms $O(1)$ DeduplicationEngine**: Fingerprints CDN photo IDs, file paths, and image dimensions to eliminate duplicate visual cards.
- **Automatic 404 Interception**: Instantly replaces failed network image URLs with verified HTTP 200 OK fallback wallpapers in 0ms.

---

## 🛠️ Tech Stack & Architecture

| Layer | Technology / Library |
| ----- | ------------------- |
| **Architecture** | Clean Architecture + MVVM + Repository Pattern |
| **UI Framework** | 100% Jetpack Compose + Material 3 |
| **Language** | Kotlin 2.0.0 |
| **Database** | Room DB 2.6+ with FTS4 Full-Text Search |
| **Image Pipeline** | Coil 3 + OkHttp 4 + WebP Transformation |
| **Pagination** | Jetpack Paging 3 (Infinite Scrolling) |
| **Live Engines** | OpenGL ES 2.0/3.0 + Android Camera2 + SensorManager |
| **Dependency Injection** | Android ViewModelScope + Coroutines Flow |
| **Build Tooling** | Gradle 8.7 + KSP + CMake C++ NDK |

---

## Repository Contents

- Website pages: index.html, features.html, faq.html, download.html and related pages
- Wallpaper catalog and category pages: catalog.json and the category folders
- Screenshots: docs/assets/screenshots/
- Support and project documents: SUPPORT.md, FAQ.md, CHANGELOG.md, ROADMAP.md and CONTRIBUTING.md

There is no Android build in this repository. To use KinotiX, install it from Google Play. To report a problem, open an issue in this repository or use the support email in SUPPORT.md.

---

## 📄 License & Attribution

KinotiX is released under the **[MIT License](LICENSE)**.

Developed with ❤️ by the KinotiX Team.

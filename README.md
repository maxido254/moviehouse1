# MovieHouse

<p align="center">
  <img src="app/src/main/res/drawable-nodpi/moviehouse_brand.webp" alt="MovieHouse Logo" width="240" style="border-radius: 20px;"/>
</p>

<p align="center">
  <strong>Free Ad-Free Android Streaming App — Movies, Series, Anime, Live TV & Offline Downloads</strong>
</p>

<p align="center">
  <a href="https://github.com/maxido254/moviehouse1/releases/latest"><img src="https://img.shields.io/badge/Download_APK-Latest-7C3AED.svg?style=for-the-badge&logo=android&logoColor=white" alt="Download MovieHouse APK"/></a>
  <a href="https://wa.me/254115710055"><img src="https://img.shields.io/badge/WhatsApp-Support-25D366.svg?style=for-the-badge&logo=whatsapp&logoColor=white" alt="MovieHouse WhatsApp Support"/></a>
</p>

<p align="center">
  <a href="https://github.com/maxido254/moviehouse1/releases"><img src="https://img.shields.io/github/v/release/solo12345689/AnyFilm?label=Version&color=red&style=for-the-badge&logo=android" alt="Latest Version"/></a>
  <a href="https://github.com/maxido254/moviehouse1"><img src="https://img.shields.io/badge/Kotlin-2.0-blue.svg?style=for-the-badge&logo=kotlin" alt="Kotlin"/></a>
  <a href="https://developer.android.com/jetpack/compose"><img src="https://img.shields.io/badge/Jetpack_Compose-Material_3-green.svg?style=for-the-badge&logo=jetpackcompose" alt="Compose"/></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge" alt="License"/></a>
</p>

---

**MovieHouse** is an Android media app for discovering and watching movies and series, using Live TV, listening to music, and managing offline downloads. It is based on the **MIT-licensed AnyFilm 4.12 source** and keeps the upstream app's Kotlin, Jetpack Compose, Material 3, and Media3 foundations, with MovieHouse branding and project-specific fixes.

> [!WARNING]
> **Download and security notice:**
> The official MovieHouse source and release builds are published in this repository. Get APKs from [MovieHouse GitHub Releases](https://github.com/maxido254/moviehouse1/releases/latest), and avoid unofficial mirrors that may distribute modified or unsafe packages. MovieHouse is a rebranded derivative; it is not an official AnyFilm distribution. See [TRADEMARK.md](TRADEMARK.md).

---

## 📱 Screenshots

<p align="center">
  <img src="assets/screenshots/home-screen.png" alt="Home Screen" width="28%" />
  <img src="assets/screenshots/search-screen.png" alt="Search Screen" width="28%" />
  <img src="assets/screenshots/livetv-screen.png" alt="Live TV Screen" width="28%" />
</p>
<p align="center">
  <img src="assets/screenshots/player-screen.png" alt="Video Player Screen" width="80%" />
</p>

---

## 🌟 Key Features

### 🎬 Multi-Source Provider Ecosystem
* **Multi-Provider Switching**: Effortlessly toggle between **MovieBox**, **Castle**, and **AniFam** directly from settings with zero configuration.
* **Regional & Localization Controls**: Full regional support (Indonesia, United States, United Kingdom, India, and more) to access region-tailored catalogues.
* **Local Micro-Engine**: Built-in on-device proxy server that handles dynamic token handshakes, feed routing, and encrypted streaming endpoints seamlessly.

### 📺 OTT Hub & Category Discovery
* **Unified OTT Explorer**: Browse trending and popular titles curated across **Netflix, Prime Video, Disney+, Apple TV+, HBO Max, Crunchyroll, and MX Player**.
* **Personalized Category Management**: Fully customize, reorder, or toggle genre and category rows on your Home screen.
* **Rich Search & Filmography**: Instant search with trending keywords, category filters, actor filmographies, and multi-provider results.

### 📡 Live TV & Live Sports
* **Live TV Channels**: High-availability HLS/DASH streaming across categories: *Sports, Movies, Entertainment, News, Kids, Music, and Documentaries*.
* **Live Sports Hub**: Up-to-the-minute sports match listings, event schedules, and direct low-latency live streams for football, cricket, basketball, and more.

### ⚡ Advanced Media3 Video Player
* **Intuitive Touch Gestures**: Swipe vertical left/right for smooth brightness and volume control; horizontal swipe for high-precision time seeking.
* **Resolution & Stream Control**: Switch between multiple stream qualities (360p, 480p, 720p, 1080p, and 4K UHD).
* **Multi-Audio & Dubs**: Seamless switching between native audio tracks and localized dubs (Hindi, English, etc.).
* **Canvas-Rendered Subtitles**: Native anti-aliased canvas subtitles with crisp typography and sync offset adjustment.
* **Cast & PiP**: Full Picture-in-Picture (PiP) multitasking and Google Cast / DLNA background streaming support.

### 📥 High-Speed Segmented Download Engine
* **Parallel Downloads**: Concurrently download multiple episodes and movies (customizable 1–10 simultaneous downloads).
* **Segmented Connections**: Multi-thread chunked connection accelerator (1–32 connections) for maximum bandwidth saturation.
* **Offline Library**: Integrated in-app downloads library with background progress notifications, pause/resume, and instant offline playback.

### 🎨 Design & Personalization
* **Dark Cinematic Theme**: Deep OLED-optimized dark theme with accent customizations (Cinematic Red, Obsidian, Amber, Neon Emerald).
* **Watchlist & Millisecond History**: Automatically saves playback down to the exact millisecond using Room Database for uninterrupted resumption.

---

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| **UI & Architecture** | 100% Kotlin, Jetpack Compose, Material 3, MVVM + Coroutines & Flow |
| **Media & Playback** | AndroidX Media3 ExoPlayer, Canvas Subtitle Engine, Picture-in-Picture |
| **Networking & HTTP** | Retrofit 2, OkHttp 4, Local In-App HTTP Proxy Server (`LocalMovieBoxServer`) |
| **Local Persistence** | AndroidX Room Database, AndroidX Preferences DataStore |
| **Image Loading** | Coil Compose |
| **Security & Optimization** | R8 Minification, Resource Shrinking, Runtime Integrity Checks |

---

## 🚀 Setup & Installation

1. Download the MovieHouse APK from the [GitHub Releases](https://github.com/maxido254/moviehouse1/releases/latest) page.
2. Enable *"Install from unknown sources"* in your Android device settings if prompted.
3. Open the app and enjoy!

---

## 🔨 Build from Source (Generate APK)

### Prerequisites
* **JDK 11+** (or Android Studio's bundled JBR)
* **Android SDK** (API 36)

### 1. Clone the Repository
```bash
git clone https://github.com/maxido254/moviehouse1.git
cd moviehouse1
```

### 2. Generate Debug APK
* **Windows (PowerShell / CMD):**
  ```powershell
  .\gradlew.bat assembleDebug
  ```
* **macOS / Linux:**
  ```bash
  ./gradlew assembleDebug
  ```
The generated APK will be at:
`app/build/outputs/apk/debug/app-debug.apk`

### 3. Generate Release APK
1. Create a `key.properties` file in the root directory with your keystore details:
   ```properties
   storeFile=release-key.jks
   storePassword=YOUR_STORE_PASSWORD
   keyAlias=YOUR_KEY_ALIAS
   keyPassword=YOUR_KEY_PASSWORD
   ```
2. Run the release build:
   * **Windows:**
     ```powershell
     .\gradlew.bat assembleRelease
     ```
   * **macOS / Linux:**
     ```bash
     ./gradlew assembleRelease
     ```
The signed release APK will be at:
`app/build/outputs/apk/release/app-release.apk`

---

## 📊 Star History

<a href="https://www.star-history.com/?repos=maxido254%2Fmoviehouse1&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=maxido254/moviehouse1&type=date&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=maxido254/moviehouse1&type=date&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=solo12345689/AnyFilm&type=date&legend=top-left" />
 </picture>
</a>

---

## 📄 License

This project is licensed under the [MIT License](LICENSE). It is a rebranded derivative of [AnyFilm](https://github.com/solo12345689/AnyFilm), and the original creator **solo12345689** retains the upstream copyright notice. The AnyFilm name and logo are not used as MovieHouse branding; see [TRADEMARK.md](TRADEMARK.md).

---

<p align="center">
  Made with ❤️ by <a href="https://github.com/maxido254">maxidoinc</a>, based on the MIT-licensed AnyFilm project by <a href="https://github.com/solo12345689">solo12345689</a>
</p>

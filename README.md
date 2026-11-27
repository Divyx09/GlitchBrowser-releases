# GlitchBrowser — Releases

Official desktop installer, Android APK releases, and release notes for **GlitchBrowser**.

- **All Releases:** [github.com/Divyx09/GlitchBrowser-releases/releases](https://github.com/Divyx09/GlitchBrowser-releases/releases)
- **Latest Version:** `v0.3.0` *(Multi-Platform Alpha · Windows 10/11 x64 + Android APK)*

---

## Release History

### `v0.3.0` — Multi-Platform Alpha: Windows Desktop + Android APK *(Latest)*
- **Windows Platform:** Windows 10 / Windows 11 (64-bit `x64`)
  - **Installer:** [`GlitchBrowser-Setup-0.3.0-x64.exe`](https://github.com/Divyx09/GlitchBrowser-releases/releases/download/v0.3.0/GlitchBrowser-Setup-0.3.0-x64.exe)
  - **SHA-256:** `87e89ebbb8ae72ea57360047d141d571396c89582763d9fd528fd80110d0c990`
- **Android Platform:** Android 8.0+ (EAS Standalone Preview Build · `io.github.divyx09.glitchbrowser`)
  - **Package:** [`GlitchBrowser-0.3.0.apk`](https://github.com/Divyx09/GlitchBrowser-releases/releases/download/v0.3.0/GlitchBrowser-0.3.0.apk)
  - **SHA-256:** `bea28c70baae6249611b7f14b62adae06cb8d766040ca8776526ab739d81bb9d`

#### Release Notes
- **GlitchBrowser for Android (Expo SDK 58 / React Native):** Native Android APK built via EAS with WebView rendering, bottom navigation bar, mobile toolbar, and multi-tab switcher.
- **Persistent Mobile Storage (`expo-sqlite`):** On-device SQLite database backing mobile bookmarks, browsing history, downloads screen, New Tab dashboard, and settings.
- **Mobile Navigation Policy:** Safe scheme enforcement and navigation handling across embedded tabs.
- **Desktop Parity Bump (`v0.3.0`):** Synchronized Windows desktop build (`GlitchBrowser-Setup-0.3.0-x64.exe`) and updated the GlitchBrowser download portal to surface both Windows `.exe` and Android `.apk` releases cleanly.

---

### `v0.2.0` — Phase 2: Browser Essentials
- **Platform:** Windows 10 / Windows 11 (64-bit `x64`)
- **Installer:** [`GlitchBrowser-Setup-0.2.0-x64.exe`](https://github.com/Divyx09/GlitchBrowser-releases/releases/download/v0.2.0/GlitchBrowser-Setup-0.2.0-x64.exe)
- **SHA-256:** `7825eda378b1ced017769ea3e4b9759edb91c96b796cca63750231890f5290a9`

#### Release Notes
- **Persistent SQLite Storage (`sql.js` WASM):** Local database with versioned migrations and atomic writes.
- **Browsing History (`glitch://history`, `Ctrl+H`):** Records visited URLs, updates page titles, supports search, per-entry deletion, and clear all.
- **Bookmarks & Folders (`glitch://bookmarks`, `Ctrl+Shift+O`):** Address-bar bookmark star toggle, folder organization, add/edit/delete bookmarks, and New Tab shortcuts.
- **Downloads Manager (`glitch://downloads`, `Ctrl+J`):** Live progress bar, cancel active downloads, open completed files, and reveal in Windows Explorer.
- **Settings & Clear Data (`glitch://settings`, `Ctrl+,`):** Configurable default search engine (Google, DuckDuckGo, Bing, Brave), startup behavior & custom homepage, and clear history, downloads, cache, or cookies.
- **Site Permissions & Shortcuts:** Interactive Allow/Deny permission banner (`media`, `geolocation`, `notifications`, `midi`), reopen closed tab (`Ctrl+Shift+T`), and `Ctrl+L` omnibox focus.

---

### `v0.1.0` — Phase 1: Core Browser MVP
- **Platform:** Windows 10 / Windows 11 (64-bit `x64`)

#### Release Notes
- Custom frameless Electron + React + TypeScript desktop browser powered by native `WebContentsView`.
- Security-first process separation (`nodeIntegration: false`, `contextIsolation: true`, `sandbox: true`, minimal typed `contextBridge` preload).
- Multi-tab management (create, switch, close, crash listeners, popup-to-tab routing).
- Smart omnibox URL normalization, search fallback, and HTTPS connection indicator.
- Integrated Chrome DevTools toggle (`F12` / `Ctrl+Shift+I`) and New Tab dashboard (`glitch://newtab`).

---

## Installing & Verifying Checksums

- **Windows:** Early alpha installers are unsigned, so Windows Defender SmartScreen may show *"Windows protected your PC"* on first run (click **More info** &rarr; **Run anyway**).
- **Android:** Sideloading `.apk` packages outside Google Play requires enabling *"Install unknown apps"* for your browser or file manager in Android settings.

Verify either downloaded artifact's SHA-256 hash in PowerShell before installing:

```powershell
Get-FileHash .\GlitchBrowser-Setup-0.3.0-x64.exe -Algorithm SHA256
Get-FileHash .\GlitchBrowser-0.3.0.apk -Algorithm SHA256
```

Compare the output against `SHA256SUMS.txt` attached to the release.

# GlitchBrowser — Releases

Official multi-platform desktop installers (`Windows`, `macOS`, `Linux`), Android APK builds, and release notes for **GlitchBrowser**.

- **All Releases:** [github.com/Divyx09/GlitchBrowser-releases/releases](https://github.com/Divyx09/GlitchBrowser-releases/releases)
- **Latest Version:** `v0.3.0` *(Multi-Platform Alpha · Windows, macOS, Linux & Android)*

---

## Release History

### `v0.3.0` — Multi-Platform Alpha: Windows, macOS, Linux & Android *(Latest)*
- **Windows (64-bit `x64`):**
  - **Installer:** [`GlitchBrowser-Setup-0.3.0-x64.exe`](https://github.com/Divyx09/GlitchBrowser-releases/releases/download/v0.3.0/GlitchBrowser-Setup-0.3.0-x64.exe) (`87,923,024` bytes)
  - **SHA-256:** `87e89ebbb8ae72ea57360047d141d571396c89582763d9fd528fd80110d0c990`
- **macOS (`arm64` Apple Silicon & `x64` Intel):**
  - **Apple Silicon:** [`GlitchBrowser-0.3.0-arm64.dmg`](https://github.com/Divyx09/GlitchBrowser-releases/releases/download/v0.3.0/GlitchBrowser-0.3.0-arm64.dmg) (`99,855,934` bytes)
  - **SHA-256 (`arm64`):** `0c726d5b3be72757e77cf1a79c8f9ed98f55be10df383a028b3f69a54146e71c`
  - **Intel Mac:** [`GlitchBrowser-0.3.0-x64.dmg`](https://github.com/Divyx09/GlitchBrowser-releases/releases/download/v0.3.0/GlitchBrowser-0.3.0-x64.dmg) (`106,946,995` bytes)
  - **SHA-256 (`x64`):** `9d57ffd9e63c45292fa1eb0699ed39e6a99a81d2096bd3af6717f3ab1959ae0f`
- **Linux (`x64` / `amd64`):**
  - **Debian / Ubuntu (`.deb`):** [`GlitchBrowser-0.3.0-amd64.deb`](https://github.com/Divyx09/GlitchBrowser-releases/releases/download/v0.3.0/GlitchBrowser-0.3.0-amd64.deb) (`86,321,748` bytes)
  - **SHA-256 (`.deb`):** `e20763cb649e4623f3099d348aa985797459f21234a763920155c0a7f109e6f7`
  - **Portable AppImage:** [`GlitchBrowser-0.3.0-x86_64.AppImage`](https://github.com/Divyx09/GlitchBrowser-releases/releases/download/v0.3.0/GlitchBrowser-0.3.0-x86_64.AppImage) (`108,822,998` bytes)
  - **SHA-256 (`.AppImage`):** `441a534aa2644671743820d99aff56f4684492466fcfbf4c314fade62d9a2c6c`
- **Android (`8.0+`, EAS Standalone Build · `io.github.divyx09.glitchbrowser`):**
  - **APK:** [`GlitchBrowser-0.3.0.apk`](https://github.com/Divyx09/GlitchBrowser-releases/releases/download/v0.3.0/GlitchBrowser-0.3.0.apk) (`83,229,880` bytes)
  - **SHA-256:** `bea28c70baae6249611b7f14b62adae06cb8d766040ca8776526ab739d81bb9d`

#### Release Notes
- **macOS Desktop Support (`.dmg`):** Native `titleBarStyle: 'hiddenInset'` traffic-light integration, native Cocoa Application/Edit/History menu bar (`Cmd+C/V`, `Cmd+Y`, `Cmd+[`/`]`), and Apple Silicon (`arm64`) + Intel (`x64`) disk images.
- **Linux Desktop Support (`.deb` & `.AppImage`):** Debian/Ubuntu `.deb` installer and portable `.AppImage` with desktop entry, MIME scheme handlers, and `1024x1024` hicolor app icon.
- **GlitchBrowser for Android (Expo SDK 58 / React Native):** Native Android APK built via EAS with WebView rendering, bottom navigation bar, mobile toolbar, multi-tab switcher, and `expo-sqlite` local storage.
- **Windows Desktop Parity (`v0.3.0`):** Synchronized Windows x64 NSIS installer and expanded GlitchBrowser website download hydration across all four platforms.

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

- **Windows (`.exe`):** Early alpha installers are unsigned, so Windows Defender SmartScreen may show *"Windows protected your PC"* on first run (click **More info** &rarr; **Run anyway**).
- **macOS (`.dmg`):** Alpha builds are ad-hoc signed without paid Apple notarization yet; after moving GlitchBrowser to Applications, open **System Settings &rarr; Privacy &amp; Security** &rarr; **Open Anyway** (or run `xattr -cr /Applications/GlitchBrowser.app`).
- **Linux (`.deb` / `.AppImage`):** Install `.deb` with `sudo apt install ./GlitchBrowser-0.3.0-amd64.deb`, or `chmod +x GlitchBrowser-0.3.0-x86_64.AppImage`.
- **Android (`.apk`):** Sideloading outside Google Play requires enabling *"Install unknown apps"* in Android settings.

Verify any downloaded artifact's SHA-256 hash against `SHA256SUMS.txt` attached to the release:

```powershell
# Windows (PowerShell)
Get-FileHash .\GlitchBrowser-Setup-0.3.0-x64.exe -Algorithm SHA256
```

```bash
# macOS / Linux
shasum -a 256 ~/Downloads/GlitchBrowser-0.3.0-arm64.dmg
sha256sum ~/Downloads/GlitchBrowser-0.3.0-amd64.deb
```

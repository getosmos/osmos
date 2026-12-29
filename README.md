<p align="center">
  <img src="assets/AppIcon.png" width="120" alt="Osmos" />
</p>

<h1 align="center">Osmos</h1>

<p align="center">
  <strong>os · m · os</strong> — Hardware-free <strong>macOS ↔ Windows &amp; Android / HarmonyOS Tablets</strong> extended display, Universal Control, window bridge, per-display audio &amp; file osmosis.
</p>

<p align="center">
  <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="https://github.com/getosmos/osmos/releases/latest">
    <img src="https://img.shields.io/github/v/release/getosmos/osmos?label=Latest&color=2563EB" alt="Latest Release" />
  </a>
  <img src="https://img.shields.io/badge/macOS-14%2B%20(Universal)-111827?logo=apple" alt="macOS 14+ Universal" />
  <img src="https://img.shields.io/badge/Windows-10%2F11%20x64-0EA5E9?logo=windows" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/Android%20%2F%20HarmonyOS-8.0%2B%20Tablet-10B981?logo=android" alt="Android 8+ / HarmonyOS Tablet" />
  <img src="https://img.shields.io/badge/UI-English%20%2F%20%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-6366F1" alt="Bilingual EN/ZH" />
  <img src="https://img.shields.io/badge/Core-Rust%20osmos--core-14B8A6" alt="Rust Core" />
  <img src="https://img.shields.io/badge/Security-X25519%20%2B%20ChaCha20-059669" alt="E2E Encrypted" />
</p>

<p align="center">
  <a href="https://github.com/getosmos/osmos/releases/latest">Download Latest Release (v4.3.11)</a> ·
  <a href="https://github.com/getosmos/osmos/releases">Releases &amp; Changelog</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="README.zh-CN.md">简体中文文档</a>
</p>

---

> [!NOTE]
> This repository distributes official pre-built **Osmos** binaries, setup guides, and signed update manifests (`latest.json`) only. Source code is not hosted here.

## Why Osmos?

Inspired by *Osmosis*, **Osmos** (`os · m · os`) puts an **`M`** bridge across your desk so **macOS, Windows, and Android / HarmonyOS tablets** behave like one cohesive workspace — with **zero HDMI dummy plugs, zero capture cards, and zero cloud accounts**.

- **Multi-Device Hub**: Discover and connect Windows PCs and Android / HarmonyOS tablets side by side, each with independent display toggles and quality profiles;
- **Turn idle Windows monitors & tablets into native macOS extended displays** over LAN or direct Gigabit Ethernet;
- **Universal Control without mirroring**: Drive native Android / HarmonyOS tablet apps directly from your Mac trackpad & keyboard with multi-finger gesture mapping;
- **Share one keyboard & mouse across every screen**, with `0 ms` local hardware cursor feel on Windows displays and automatic cursor hide/wake on tablet touch;
- **Detach individual Mac app windows onto Windows** via Window Bridge without switching the whole screen;
- **Per-display audio routing**: Bidirectional low-latency audio plus automatic "sound follows whichever screen the app is on" routing;
- **Instant English / Simplified Chinese switching** on macOS and Windows (follows system language by default, live switch without restarting).

---

## What's New in v4.3.11

- **Automatic Display Detection & Smart Recommendations**: Detects connected monitor resolution, refresh rate, physical size, and orientation to recommend optimal Retina/HiDPI scaling, supersampling, frame rate, and bitrate (4K `2.0x`/`1.5x` HiDPI, high-refresh, ultrawide, and portrait displays adapt automatically).
- **Single-Pass Async Metal 5K → 4K Scaler**: Replaced multi-pass scaling with a fused Catmull-Rom NV12 Metal kernel, eliminating HiDPI `1.5x` stutter and lowering GPU latency.
- **Cross-Monitor Alignment & Input Hotfixes**: Improved physical edge alignment across heterogeneous displays, eliminated dual overlapping cursors during handoff, isolated `.privateState` modifier injection with authoritative 8-bit modifier sync (fixing sticky keys), and redesigned the Control UI by priority.
- **Comprehensive Security & Stability Hardening**:
  - Lock-free SPSC real-time audio rings (eliminating RT audio callback locks and allocations);
  - Upgraded pairing codes to 26-char Base32 (130-bit entropy, legacy compatible) and `v2:` PBKDF2-HMAC-SHA256 (200k-iter) discovery beacon tags (short-PIN Wi-Fi broadcast suppressed);
  - Mandatory Ed25519 signature + anti-rollback enforcement for Windows self-updates, HTTPS-only update URLs, and `LOAD_LIBRARY_SEARCH_SYSTEM32` DLL hijacking protection;
  - `O_NOFOLLOW` / reparse-point guards and receive quotas on file transfers, AEAD `rx_counter` desync protection on tampered packets, and bounds checks across KVM/video/clipboard paths.
- **Build & Privacy Hygiene**: Stripped debug symbols and remapped build paths in Mac, Windows, and Android native binaries, and removed macOS resource-fork metadata from update archives.

---

## Key Capabilities

- **Hardware-Free High-DPI Extended Displays**
  - Hardware-accelerated H.264 & **HEVC (H.265)** pipeline supporting **1.33× 2K / 1.5× 2.8K / 2.0× 4K supersampling**, CAS sharpening, and Full Range (0–255) color.
  - Four one-click quality presets (**Data Saver / Balanced / Crisp Text / Lossless Pro**) scaling up to **120 fps / 250 Mbps** over Gigabit Ethernet.
  - Flexible multi-display layouts (**Extended Only / Mac Primary Only / Dual Extended / Pause Back to Windows**).
- **Bidirectional KVM, Universal Control & `0 ms` Hardware Cursor**
  - Visual topology canvas with automatic anti-overlap placement matching your physical desk layout.
  - Zero-stall mouse hot path, paired drag events, full macOS special-key/modifier masks, and edge anti-jitter guards.
  - Native Mac trackpad → Android / HarmonyOS tablet Universal Control (Accessibility or ADB shell backend) without screen mirroring.
- **Window Bridge**
  - Drag individual Mac application windows across the screen edge or press `⌥⌘W` to float them as independent windows on the Windows desktop — resize, minimize, and return cleanly anytime.
- **Bidirectional Clipboard & On-Demand Virtual File Osmosis**
  - Sync text, rich content, images, and files both ways; copying massive files/folders from Mac uses a **lazy virtual-file channel** that transfers data only when pasted on Windows, alongside direct cross-screen drag & drop.
- **Bidirectional & Per-Display Audio Routing**
  - Low-latency ADPCM streaming via `osmos-core` with automatic mute handoff and per-display routing so audio follows the screen where your app lives.
- **End-to-End Encrypted Transport & Signed Self-Updates**
  - Powered by the shared Rust core **`osmos-core`**: **`X25519`** key exchange + **`ChaCha20-Poly1305` AEAD** encryption with high-entropy pairing code authentication (26-char Base32, legacy compatible).
  - Built-in GitHub Releases updater verified locally via **`SHA-256` + `Ed25519` digital signatures**, plus accurate one-click encrypted push updates to connected Windows PCs.
- **Bilingual UI (English / 简体中文)**
  - Follow OS language automatically, or switch live in **macOS Settings → Language** or **Windows tray → Language / 语言**.

---

## Privacy & Security

- **100% Local Peer-to-Peer**: Video, input, clipboard, audio, and file traffic stay strictly inside your LAN or direct Ethernet cable. **No relay servers, no login, no telemetry.**
- **Signed Update Chain**: Every update check and binary download is verified against an embedded Ed25519 public key before installation.

---

## Downloads

Get the latest binaries from **[GitHub Releases](https://github.com/getosmos/osmos/releases/latest)**:

| File | Audience | Description |
| --- | --- | --- |
| `Osmos-v4.3.11.zip` | **Recommended (Full Bundle)** | Contains `Mac端/Osmos.app`, Gatekeeper helper script, `Windows端/Osmos.exe`, `Android平板端/Osmos-android.apk`, and setup guides |
| `Osmos-mac-v4.3.11.zip` | macOS Update Only | Universal macOS app (Apple Silicon + Intel) for manual or automatic updates |
| `Osmos-win-v4.3.11.exe` | Windows Client Only | Portable single-file Windows 10/11 x64 binary (no installer required) |
| `Osmos-android-v4.3.11.apk` | Android / HarmonyOS Tablet | Tablet client APK (internal app version `v4.3.1 Build 56`, supports wireless extended display & Universal Control) |
| `latest.json` | Update Manifest | Signed metadata (`SHA-256` + `Ed25519`) consumed by the in-app updater |

---

## System Requirements

- **macOS**: macOS 14.0 (Sonoma) or later (Universal: Apple Silicon & Intel).
- **Windows**: Windows 10 / Windows 11 64-bit (uses D3D11VA hardware decode with automatic software fallback; Microsoft's **HEVC Video Extensions from Device Manufacturer** is recommended for HEVC streams).
- **Android / HarmonyOS Tablet**: Android 8.0+ (arm64-v8a) or compatible HarmonyOS tablet with hardware video decoding.
- **Network & Firewall Ports** (same LAN or direct Gigabit Ethernet):
  - `TCP 19840` (configurable base port): Display video stream, Window Bridge, audio, control channel, and remote Windows updates
  - `TCP 19841` (`base + 1`): Bidirectional KVM / Universal Control input, hardware cursor, and clipboard sync
  - `TCP 19842` (`base + 2`): High-speed file transfer, on-demand virtual files, and drag-and-drop
  - `UDP 19843` / Bonjour: Zero-config LAN auto-discovery

---

## Quick Start

### 1. Set Up macOS (`Osmos.app`)
1. Drag **`Osmos.app`** into your **`Applications`** folder.
2. **Clear macOS Quarantine on First Launch**: Because this indie build is not notarized with an Apple Developer ID certificate, macOS may warn that the app *"is damaged"* or *"from an unidentified developer"*:
   - Double-click the bundled **`首次打开前-解除系统拦截.command`** helper (or run `xattr -cr /Applications/Osmos.app` in Terminal), then launch **Osmos**.
3. **Grant Required Permissions**:
   - Open **System Settings → Privacy & Security**, add and enable **`Osmos`** under **Screen & System Audio Recording** and **Accessibility**.
   - Click **Allow** if prompted for **Local Network** access on macOS 15+.

### 2. Run Windows Client (`Osmos.exe`)
1. Extract **`Osmos.exe`** to a permanent folder and double-click to run (it lives in the Windows system tray).
2. If Windows SmartScreen appears, click **More info → Run anyway**, and allow private/public network firewall access when prompted.
3. Leave host blank to auto-discover your Mac on the LAN, or right-click the tray icon → **Connection Settings** to enter a direct Ethernet IP or high-entropy pairing code (26-char Base32, legacy compatible).

### 3. Optional: Android / HarmonyOS Tablet (`Osmos-android-v4.3.11.apk`)
1. Install the APK on your tablet and connect to the same Wi-Fi network as your Mac.
2. Open the app, select your discovered Mac (or enter its IP & pairing code), and choose **Wireless Extended Display** or **Universal Control**.
3. For headless **Universal Control** (driving native tablet apps with Mac trackpad & keyboard):
   - **Route A (No ADB)**: Enable the **Osmos Accessibility Service** in tablet system settings.
   - **Route B (Optional ADB Shell Smooth Pointer)**: Start the local shell input helper via `adb shell` for lower-latency system-level pointer injection.

### 4. Connect & Update
- First launch opens a **4-step onboarding guide** on Mac (reopen anytime via `?` in the toolbar).
- Later updates can be checked and applied in-place from **System & Advanced → Check for Updates**, with accurate one-click push updates for connected Windows PCs whenever a newer Windows binary is available.

---

## Global Hotkeys

| Shortcut | Action |
| --- | --- |
| Mac `⌘⌥⇧M` / Win `Ctrl+Alt+Shift+M` | Pause / Resume extended displays (return monitors to Windows) |
| Mac `⌘⇧⌥K` / Win `Ctrl+Alt+Shift+K` | Reclaim / Pause cross-device KVM control |
| Mac `⌥⌘W` | Send focused Mac window to Windows (or bring it back) |
| Win `Ctrl+Alt+Shift+S` | Cycle target Windows monitor |
| Win `Ctrl+Alt+Shift+Q` | Quit Windows `Osmos.exe` completely |

---

## FAQ

1. **macOS says "Osmos is damaged and can't be opened" or "Unidentified developer".**
   macOS Gatekeeper attaches `com.apple.quarantine` to downloaded apps without paid notarization. Run `xattr -cr /Applications/Osmos.app` (or double-click the bundled `.command` helper) once before opening.
2. **Extended screen turns black after updating to a new version.**
   macOS TCC screen-recording permissions may hold onto the previous binary signature. Open **System Settings → Privacy & Security → Screen & System Audio Recording**, remove `Osmos` with **`-`**, add it again with **`+`**, and restart the app.
3. **Auto-discovery fails or direct Ethernet times out.**
   - Ensure the macOS firewall allows incoming traffic on `19840–19842/TCP` and `19843/UDP`.
   - If using a VPN/proxy client in **TUN mode**, add bypass rules for `10.0.0.0/8`, `169.254.0.0/16`, `172.16.0.0/12`, and `192.168.0.0/16`.
   - For **direct Gigabit Ethernet**, connect both ports with an Ethernet cable and set Preferred Link to **Auto (Ethernet First)** or **Direct Ethernet**.
4. **Windows shows an HEVC decoder error or black screen.**
   Install Microsoft's **HEVC Video Extensions**, or switch Video Codec to **H.264** in Osmos Display & Quality settings.
5. **Ctrl/Cmd shortcuts like `Control + ←/→` feel swapped from Windows.**
   When **Ctrl ⇄ Cmd Swap** is enabled on Mac, press **`Win + ←/→`** on the Windows keyboard to send macOS `Control + ←/→` (Switch Spaces), and **`Ctrl + ←/→`** to send `Command + ←/→` (line start/end).

---

<p align="center">
  <a href="README.zh-CN.md">阅读简体中文完整使用指南 →</a>
</p>

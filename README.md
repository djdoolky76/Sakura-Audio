<div align="center">

<img src="assets/sakura_audio_headphones.png" alt="Sakura Audio Logo" width="140" />

# Sakura Audio

**Dual Bluetooth Speaker Combiner & Low-Latency Desktop Audio Mixer**

Combine two Bluetooth speakers into one synchronized audio output across **Windows**, **Linux**, and **macOS** — inspired by Voicemeeter and crafted with a sleek Sakura Plum & Pink studio interface.

<p>
  <a href="https://github.com/djdoolky76/Sakura-Audio/releases/latest">
    <img src="https://img.shields.io/github/v/release/djdoolky76/Sakura-Audio?style=for-the-badge&color=E891A3&labelColor=352132&label=Release" alt="Latest Release" />
  </a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-CC90E8?style=for-the-badge&labelColor=352132" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/Linux-x86__64%20(PipeWire)-E891A3?style=for-the-badge&labelColor=352132" alt="Linux x86_64" />
  <img src="https://img.shields.io/badge/macOS-Universal%20(M1--M4%20%2B%20Intel)-CC90E8?style=for-the-badge&labelColor=352132" alt="macOS Universal" />
  <a href="https://github.com/djdoolky76/Sakura-Audio/releases">
    <img src="https://img.shields.io/github/downloads/djdoolky76/Sakura-Audio/total?style=for-the-badge&color=5CE08A&labelColor=352132&label=Downloads" alt="Downloads" />
  </a>
</p>

<p>
  <a href="https://github.com/djdoolky76/Sakura-Audio/releases/latest"><b>Download Latest Release</b></a>
  &nbsp;•&nbsp;
  <a href="#-features">Features</a>
  &nbsp;•&nbsp;
  <a href="#-downloads">Downloads</a>
  &nbsp;•&nbsp;
  <a href="#-quick-start">Quick Start</a>
  &nbsp;•&nbsp;
  <a href="#-credits">Credits</a>
</p>

</div>

---

## ✨ Features

- **🎧 Dual Bluetooth Combiner (`A1` & `A2`)** — Stream system audio simultaneously to two Bluetooth speakers (or any two audio devices) on isolated real-time threads (**WASAPI** on Windows, **PipeWire / PulseAudio** on Linux, **Core Audio `AUHAL`** on macOS).
- **⏱️ Adaptive Clock-Drift Sync** — Per-speaker 4-point Catmull-Rom cubic resampling with live PI clock-drift locking keeps both Bluetooth speakers perfectly aligned over long listening sessions.
- **🎛️ Millisecond Delay Alignment & Calibration Tools** — Dial out speaker latency differences from `0.0 ms` to `250.0 ms` (`0.5 ms` precision + quick `-5 / -1 / +1 / +5 / 0` nudge controls) using built-in **Sync Click** pulses and **L / R Check** stereo chimes.
- **🔀 Instant Stereo Routing Modes** — One-click presets for **Dual Stereo**, **True L/R Split** (turn two Bluetooth speakers into a real Left + Right stereo pair), and **Dual Mono**, plus per-speaker **Gain**, **Mute**, **Solo**, and **180° Phase Invert**.
- **📊 60 FPS Live Recessed VU Meters & Mini-Widget** — Voicemeeter-inspired 24-segment stereo LED meters (`-48` to `0 dB`) with peak hold, switchable **`A1 / A2`** or **`OUT / BUS`** view, live rendering while dragging, and a **Compact Mini-Widget** mode.
- **🔊 Desktop Volume Sync & 1-Click Quick Resync** — Control combined output volume and mute right from your desktop sound controls, with a 1-click **`↻ Resync`** button in the top bar to immediately re-lock Bluetooth audio.
- **⚡ Seamless Startup & Auto-Reconnect** — Optional silent startup (Windows Fast-Logon Tray, Linux XDG Autostart, macOS LaunchAgent) that automatically reconnects when your Bluetooth speakers power back on.
- **🚀 Built-In In-App Updates** — Check for new releases directly from **Settings → About** with automatic cryptographic verification.

---

## 📦 Downloads

Grab the build for your operating system from the **[Latest Release](https://github.com/djdoolky76/Sakura-Audio/releases/latest)**:

| Platform | Edition | File | Notes |
| :--- | :--- | :--- | :--- |
| **Windows 10 / 11 (x64)** | **Full Installer** *(Recommended)* | `SakuraAudio-Setup-x64.exe` | One-click setup with shortcuts, clean Uninstaller, Fast-Logon tray startup, and optional dedicated **Sakura Audio** virtual bus setup. |
| **Windows 10 / 11 (x64)** | **Portable Edition** | `SakuraAudio-Portable-x64.zip` | Zero installation — extract anywhere and run `SakuraAudio.exe`. Stores `config.ini` beside the app. |
| **Linux (`x86_64`)** | **Archive + Installer** | `SakuraAudio-Linux-x86_64.tar.gz` | Native PipeWire & PulseAudio build — auto-creates a silent **`Sakura Audio`** virtual bus with zero extra drivers. Run `./install.sh` to add the app launcher & icon. |
| **macOS 12+ (Universal)** | **Apple Silicon + Intel** | `SakuraAudio-macOS-Universal.dmg` | Native Universal `.app` (`arm64` + `x86_64`) with Retina HiDPI rendering. Drag **Sakura Audio.app** into **Applications**. |

---

## 🚀 Quick Start

### Windows
1. Run **`SakuraAudio-Setup-x64.exe`** (recommended: pick the WHQL-signed Virtual Bus or Silent S/PDIF Bus so Windows routes all system audio into Sakura Audio).
2. Click **`A1 ▼`** and **`A2 ▼`** in the top bar to pick your two Bluetooth speakers.
3. Click **`Set Default`** if not already active, then fine-tune **Sync Delay** with **`Sync Click`** if needed.

### Linux (PipeWire / PulseAudio)
1. Extract `SakuraAudio-Linux-x86_64.tar.gz` and run `./install.sh` (or run `./SakuraAudio` directly).
2. Sakura Audio automatically creates a silent **`Sakura Audio`** virtual bus on PipeWire / PulseAudio — no extra driver install needed!
3. Select your two Bluetooth speakers on **`A1`** and **`A2`**, and click **`Set Default`**.

### macOS (Apple Silicon & Intel)
1. Open `SakuraAudio-macOS-Universal.dmg` and drag **Sakura Audio.app** into **Applications**.
2. Install **[BlackHole 2ch](https://existential.audio/blackhole/)** (`brew install blackhole-2ch`) so macOS can route system audio into Sakura Audio silently.
3. Pick **BlackHole 2ch** as your Audio Bus, select your two Bluetooth speakers on **`A1`** and **`A2`**, and click **`Set Default`**.

---

## 💖 Credits

- Windows virtual audio bus powered by **[VB-CABLE](https://vb-audio.com/Cable/)** from **[VB-Audio](https://vb-audio.com/)** — massive thanks for the rock-solid, Microsoft WHQL-signed virtual audio cable that plays nice with Secure Boot and anti-cheat.
- Linux driverless audio bus powered by **[PipeWire](https://pipewire.org/)** & **[PulseAudio](https://www.freedesktop.org/wiki/Software/PulseAudio/)**.
- macOS virtual audio bus support powered by **[BlackHole](https://existential.audio/blackhole/)** from **[Existential Audio](https://existential.audio/)**.
- Interface, windowing & typography crafted with **[Dear ImGui](https://github.com/ocornut/imgui)**, **[SDL2](https://www.libsdl.org/)**, **[Inter](https://rsms.me/inter/)**, **[Ruda](https://fonts.google.com/specimen/Ruda)**, and **[Font Awesome](https://fontawesome.com/)**.

---

<div align="center">

© 2026 - Sakura | Made with 💖 by **djdoolky76**

</div>
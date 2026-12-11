<div align="center">

<img src="assets/sakura_audio_headphones.png" alt="Sakura Audio Logo" width="140" />

# Sakura Audio

**Dual Bluetooth Speaker Combiner & Low-Latency Windows Audio Mixer**

Combine two Bluetooth speakers into one synchronized audio output — inspired by Voicemeeter and crafted with a sleek Sakura Plum & Pink studio interface.

<p>
  <a href="https://github.com/djdoolky76/Sakura-Audio/releases/latest">
    <img src="https://img.shields.io/github/v/release/djdoolky76/Sakura-Audio?style=for-the-badge&color=E891A3&labelColor=352132&label=Release" alt="Latest Release" />
  </a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-CC90E8?style=for-the-badge&labelColor=352132" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/Engine-WASAPI%20%2B%20DX11-E891A3?style=for-the-badge&labelColor=352132" alt="WASAPI + DirectX 11" />
  <a href="https://github.com/djdoolky76/Sakura-Audio/releases">
    <img src="https://img.shields.io/github/downloads/djdoolky76/Sakura-Audio/total?style=for-the-badge&color=5CE08A&labelColor=352132&label=Downloads" alt="Downloads" />
  </a>
</p>

<p>
  <a href="https://github.com/djdoolky76/Sakura-Audio/releases/latest"><b>Download Latest Release</b></a>
  &nbsp;•&nbsp;
  <a href="#-features">Features</a>
  &nbsp;•&nbsp;
  <a href="#-editions">Editions</a>
  &nbsp;•&nbsp;
  <a href="#-quick-start">Quick Start</a>
  &nbsp;•&nbsp;
  <a href="#-credits">Credits</a>
</p>

</div>

---

## ✨ Features

- **🎧 Dual Bluetooth Combiner (`A1` & `A2`)** — Stream Windows system audio simultaneously to two Bluetooth speakers (or any two audio devices) on isolated MMCSS Pro Audio WASAPI threads.
- **⏱️ Adaptive Clock-Drift Sync** — Per-speaker 4-point Catmull-Rom cubic resampling with live PI clock-drift locking keeps both Bluetooth speakers perfectly aligned over long listening sessions.
- **🎛️ Millisecond Delay Alignment & Calibration Tools** — Dial out speaker latency differences from `0.0 ms` to `250.0 ms` (`0.5 ms` precision + quick `-5 / -1 / +1 / +5 / 0` nudge controls) using built-in **Sync Click** pulses and **L / R Check** stereo chimes.
- **🔀 Instant Stereo Routing Modes** — One-click presets for **Dual Stereo**, **True L/R Split** (turn two Bluetooth speakers into a real Left + Right stereo pair), and **Dual Mono**, plus per-speaker **Gain**, **Mute**, **Solo**, and **180° Phase Invert**.
- **📊 60 FPS Live Recessed VU Meters & Mini-Widget** — Voicemeeter-inspired 24-segment stereo LED meters (`-48` to `0 dB`) with peak hold, switchable **`A1 / A2`** or **`OUT / BUS`** view, live rendering during window drag, and a **Compact Mini-Widget** mode.
- **🔊 Native Windows Taskbar Volume & Quick Resync** — Control combined output volume and mute directly from the Windows taskbar, with a 1-click **`↻ Resync`** button in the top bar and tray menu to immediately re-lock Bluetooth audio.
- **⚡ Fast-Logon Silent Tray Startup** — Optional Windows Fast-Logon startup launches straight into the System Tray at **0% GPU** and minimal memory, automatically reconnecting when your Bluetooth speakers power on.
- **🚀 Built-In In-App Updates** — Check for and apply new builds directly from **Settings → About** without needing to re-run the installer from scratch.

---

## 📦 Editions

Grab the edition that fits your setup from the **[Latest Release](https://github.com/djdoolky76/Sakura-Audio/releases/latest)**:

| Edition | File | Best For |
| :--- | :--- | :--- |
| **Full Installer** *(Recommended)* | `SakuraAudio-Setup-x64.exe` | One-click setup with Desktop & Start Menu shortcuts, clean Uninstaller, Fast-Logon tray startup, and optional dedicated **Sakura Audio** virtual bus setup. |
| **Portable Edition** | `SakuraAudio-Portable-x64.zip` | Zero installation — extract anywhere and run `SakuraAudio.exe`. Stores `config.ini` right beside the app. |

> **Requirements:** Windows 10 or Windows 11 (64-bit) · DirectX 11 capable GPU (software fallback included) · Two Bluetooth speakers or any two audio output devices.

---

## 🚀 Quick Start

1. **Install & Launch** — Run `SakuraAudio-Setup-x64.exe` (recommended: select the WHQL-signed Virtual Bus or Silent S/PDIF Bus so Windows routes all system audio into Sakura Audio).
2. **Pick Your Two Speakers** — Click **`A1 ▼`** and **`A2 ▼`** in the top bar to select your two Bluetooth speakers.
3. **Sync & Enjoy** — Click **`Set Default`** if not already active. If one speaker sounds slightly ahead of the other, toggle **`Sync Click`** and nudge its **Sync Delay** until both clicks merge into one.

---

## 💖 Credits

- Virtual audio bus driver powered by **[VB-CABLE](https://vb-audio.com/Cable/)** from **[VB-Audio](https://vb-audio.com/)** — massive thanks for the rock-solid, Microsoft WHQL-signed virtual audio cable that works cleanly with Secure Boot and game anti-cheat.
- Interface & typography crafted with **[Dear ImGui](https://github.com/ocornut/imgui)**, **[Inter](https://rsms.me/inter/)**, **[Ruda](https://fonts.google.com/specimen/Ruda)**, and **[Font Awesome](https://fontawesome.com/)**.

---

<div align="center">

© 2026 - Sakura | Made with 💖 by **djdoolky76**

</div>
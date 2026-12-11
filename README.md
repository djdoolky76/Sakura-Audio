# Sakura Audio

**Dual-Bluetooth speaker combiner & low-latency Windows WASAPI audio mixer** with adaptive clock-drift sync, millisecond delay alignment, and a Voicemeeter-inspired Sakura Plum & Pink interface.

## Download

Grab the latest build from **[Releases](https://github.com/djdoolky76/Sakura-Audio/releases/latest)**:

- **SakuraAudio-Setup-x64.exe** — Full Windows Installer & Uninstaller (shortcuts, Fast-Logon tray startup, optional WHQL-signed Virtual Bus setup).
- **SakuraAudio-Portable-x64.zip** — Standalone Portable Edition (stores config.ini beside SakuraAudio.exe).
- **SakuraAudio.exe** — Standalone binary used automatically by the built-in Online Updater.
- **manifest.json & SHA256SUMS.txt** — Signed release metadata and SHA-256 checksums verified before applying updates.

## Online Updater Manifest

Sakura Audio checks for updates using:

`
https://github.com/djdoolky76/Sakura-Audio/releases/latest/download/manifest.json
`

Every download is verified against its **SHA-256 checksum** and x64 PE header before updating.

### Manual Checksum Verification (PowerShell)

`powershell
Get-FileHash .\SakuraAudio-Setup-x64.exe -Algorithm SHA256
`

Compare the output against SHA256SUMS.txt on the release page.

---
© 2026 - Sakura | Made with 💖 by djdoolky76
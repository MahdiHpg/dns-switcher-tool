# 🌐 DNS Switcher

**Fast, modern DNS switcher for Windows** — built with **Rust + Tauri 2**, featuring live latency benchmarks, sanctions/403 connectivity checks, custom profiles with drag & drop, DoH/IPv6 support, and a tiny ~3 MB portable binary.

[⬇️ Download Latest Release](https://github.com/MahdiHpg/dns-switcher-tool/releases/latest) • [🇮🇷 مستندات کامل فارسی (Persian Docs)](README.fa.md)

![Screenshot](./docs/screenshot.png)

<div align="center">

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D6?style=flat-square)
![Tauri](https://img.shields.io/badge/Tauri-2.x-24C8DB?style=flat-square&logo=tauri&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-1.77%2B-000000?style=flat-square&logo=rust&logoColor=white)
![Size](https://img.shields.io/badge/binary-~3%20MB-success?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

</div>

---

## ✨ Features

- 🚀 **One-Click DNS Switching** across multiple network adapters simultaneously
- ⚡ **Live Ping & Benchmark** — real-time latency badges for every DNS server
- 🎯 **Fastest DNS Auto-Select** — tests all servers concurrently and switches to the lowest latency
- 🩺 **Sanctions / 403 Connectivity Checker** — live reachability check for Docker, OpenAI, Epic Games, Spotify, and npm
- 📌 **System Tray Integration** — quick profile switching and DNS cache flush without cluttering the taskbar
- 🌐 **IPv6 & DNS-over-HTTPS (DoH)** support on Windows 11
- 🗂️ **Custom Color-Coded Profiles** (General, Gaming, Dev, Iran, Custom) with **Drag & Drop** reordering
- 📥 **`.bat` Import** — automatically parses existing `netsh` scripts, plus **Export/Import JSON** and remote URL sync
- 🌙 **Dark / Light Themes**, customizable accent colors, font sizes, and **RTL Persian** UI (`Vazirmatn`)
- 🧹 **One-Click DHCP Reset & Flush DNS** + hidden/virtual adapter visibility
- 🛡️ **No Admin Needed for Install** — UAC prompt appears only when applying DNS changes
- 🔐 **100% Local & Private** — zero telemetry, all configs stored in `%APPDATA%\DNS Switcher\data\`

---

## ⬇️ Download & Install

Grab the latest build from **[Releases](https://github.com/MahdiHpg/dns-switcher-tool/releases/latest)** or [mahdi-hp.ir](https://mahdi-hp.ir):

| File | Description | Size |
| --- | --- | --- |
| `DNS-Switcher-Setup-1.2.0.exe` | Standard Windows Installer (NSIS, per-user — no admin needed) | ~1.4 MB |
| `DNS-Switcher-Portable-1.2.0.exe` | Portable single executable — run anywhere | ~3.3 MB |

**Requirements:** Windows 10 / 11 (64-bit) & Microsoft Edge WebView2 Runtime (built into modern Windows).

---

## 🛠️ Build from Source

**Prerequisites:** [Rust 1.77+](https://rustup.rs) (`x86_64-pc-windows-msvc`), MSVC Build Tools + Windows SDK, [Node.js 18+](https://nodejs.org).

```bash
npm install
npm run dev        # Run in development mode (tauri dev)
npm run build      # Build Installer + Portable binary (tauri build)
npm test           # Run Rust storage & parser tests (cargo test)
```

---

## 🧠 Architecture

```text
renderer/app.js  →  window.api.*  →  tauri-bridge.js  →  Rust #[tauri::command]
                                                              ↓
                                                   store/*  +  dns_service/*
```

- **Backend:** Rust + Tauri 2 + PowerShell/`netsh`
- **Frontend:** Vanilla HTML / CSS / JavaScript (zero framework bloat)

---

## 👤 Author & License

Built by **Mahdi Heydarpour** — [mahdi-hp.ir](https://mahdi-hp.ir) · [github.com/MahdiHpg](https://github.com/MahdiHpg)

Released under the [MIT License](./LICENSE). If this tool helped you, a ⭐ **Star** is always appreciated!

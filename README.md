<div align="center">

<img src="assets/hivox-logo.svg" alt="Hivox Proxy Logo" width="112" />

# Hivox

**Modern cross-platform Proxy client for Windows and Android**  
Built-in **Xray-core** and **sing-box** cores, **Proxy** and **TUN** modes, and a **Material 3** interface.

[![Latest Release](https://img.shields.io/github/v/release/GagaNojka228/Hivox?style=for-the-badge&color=6750A4&label=Release)](https://github.com/GagaNojka228/Hivox/releases/latest)
[![Total Downloads](https://img.shields.io/github/downloads/GagaNojka228/Hivox/total?style=for-the-badge&color=006A6A&label=Downloads)](https://github.com/GagaNojka228/Hivox/releases)
[![Windows x64](https://img.shields.io/badge/Windows-10%20%2F%2011%20(x64)-0078D4?style=for-the-badge&logo=windows&logoColor=white)](#download-v214)
[![Android](https://img.shields.io/badge/Android-APK-3DDC84?style=for-the-badge&logo=android&logoColor=black)](#download-v214)
[![Support the Project](https://img.shields.io/badge/Support-DonateX-FF5E5B?style=for-the-badge)](https://donatex.gg/donate/gaganojka228)

[Interface](#-interface) · [Download](#-download-v214) · [Features](#-features) · [Protocols](#-supported-protocols) · [Quick Start](#-quick-start) · [SHA-256](#-integrity-verification-sha-256) · [Support](#-support-the-project)

</div>

---

## 🖥️ Interface

| Connected (telemetry & speed graph) | Main screen (server list) |
| :---: | :---: |
| [![Hivox Proxy — Connected](assets/hivox-windows-connected.png)](assets/hivox-windows-connected.png) | [![Hivox Proxy — Main screen](assets/hivox-windows-main.png)](assets/hivox-windows-main.png) |

---

## 📦 Download (v2.1.4)

The latest builds are available on the [Releases](https://github.com/GagaNojka228/Hivox/releases/latest) page.

| Platform | File | Description | Size | Download |
| :--- | :--- | :--- | :---: | :---: |
| **Windows 10/11 (x64)** | `Hivox-Setup-v2.1.4-win-x64.exe` | Installer (all-in-one, recommended) | ~158.8 MB | [Download EXE](https://github.com/GagaNojka228/Hivox/releases/download/v2.1.4/Hivox-Setup-v2.1.4-win-x64.exe) |
| **Windows 10/11 (x64)** | `Hivox-Portable-v2.1.4-win-x64.zip` | Portable version (no install required) | ~99.9 MB | [Download ZIP](https://github.com/GagaNojka228/Hivox/releases/download/v2.1.4/Hivox-Portable-v2.1.4-win-x64.zip) |
| **Android (arm64-v8a)** | `Hivox-v2.1.4-android.apk` | Smartphone installer package | ~41.7 MB | [Download APK](https://github.com/GagaNojka228/Hivox/releases/download/v2.1.4/Hivox-v2.1.4-android.apk) |
| **Checksums** | `SHA256SUMS.txt` | File integrity checksums | ~288 B | [Download TXT](https://github.com/GagaNojka228/Hivox/releases/download/v2.1.4/SHA256SUMS.txt) |

---

## ✨ Features

- **Two built-in cores:** `Xray-core` and `sing-box` are bundled directly inside the build — no extra downloads required.
- **Operating modes:** System **Proxy** (HTTP / SOCKS5, no administrator rights required) and full **TUN** mode for all traffic.
- **Subscriptions & import:** Add subscriptions by URL, scheduled auto-updates, bulk link import, and Clash YAML support.
- **Smart server list:** Real-time search, sorting by ping and name, availability checks (TCP/ICMP), and country display (GeoIP).
- **Built-in diagnostics:** *DNS Leak Test* and *Speed Test* directly through the active proxy.
- **Material 3 interface:** Dark and light themes, real-time speed graph, system tray integration, and connection history.

---

## 🛡️ Supported Protocols

| Protocol | Support | Core |
| :--- | :---: | :--- |
| **VLESS** (Reality / Vision / gRPC / WS) | ✅ | Xray-core / sing-box |
| **VMess** | ✅ | Xray-core / sing-box |
| **Trojan** | ✅ | Xray-core / sing-box |
| **Shadowsocks** | ✅ | Xray-core / sing-box |
| **Hysteria2** | ✅ | sing-box |
| **TUIC** | ✅ | sing-box |

---

## 🚀 Quick Start

### Windows (x64)
1. Download **`Hivox-Setup-v2.1.4-win-x64.exe`** and run the installer (or extract **`Hivox-Portable-v2.1.4-win-x64.zip`** to any folder and launch `Hivox.exe`).
2. Click **`+`** to add a subscription URL or an individual server configuration.
3. Select a server from the list and press the connect button.

### Android
1. Download **`Hivox-v2.1.4-android.apk`** to your device and allow installation from your browser or file manager.
2. Open **Hivox**, then add a subscription or server configuration.
3. Press the connect button and confirm creating the network profile in Android.

---

## 🔐 Integrity Verification (SHA-256)

SHA-256 checksums for every release are published in `SHA256SUMS.txt` on the [Releases](https://github.com/GagaNojka228/Hivox/releases/latest) page.

**Verify in Windows PowerShell:**
```powershell
Get-FileHash .\Hivox-Setup-v2.1.4-win-x64.exe -Algorithm SHA256
```

<details>
<summary>Show SHA-256 for v2.1.4</summary>

```text
7e18d8069a2248d62c3396ac708f6b123d303d12382e2c13370cb698ce0b1411  Hivox-Portable-v2.1.4-win-x64.zip
bf4dbdc51af2cfbe476272b3bc37e17ddd1d0f58d41a5b592b84c5dcfe3185a2  Hivox-Setup-v2.1.4-win-x64.exe
e48f5c2dd446d9cc1bb8623da21b912171581b815f9a5b18377a6cb179aad2b2  Hivox-v2.1.4-android.apk
```

</details>

---

## ❤️ Support the Project

If **Hivox Proxy** has been useful to you, you can support ongoing development and future updates:

[![Support on DonateX](https://img.shields.io/badge/Support%20the%20Project-DonateX-FF5E5B?style=for-the-badge)](https://donatex.gg/donate/gaganojka228)

👉 https://donatex.gg/donate/gaganojka228

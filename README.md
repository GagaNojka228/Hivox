<div align="center">

<img src="assets/hivox-logo.svg" alt="Hivox Proxy Logo" width="112" />

# Hivox

**Современный кроссплатформенный Proxy-клиент для Windows и Android**  
Встроенные ядра **Xray-core** и **sing-box**, режимы **Proxy** и **TUN**, интерфейс в стиле **Material 3**.

[![Latest Release](https://img.shields.io/github/v/release/GagaNojka228/Hivox?style=for-the-badge&color=6750A4&label=Release)](https://github.com/GagaNojka228/Hivox/releases/latest)
[![Total Downloads](https://img.shields.io/github/downloads/GagaNojka228/Hivox/total?style=for-the-badge&color=006A6A&label=Downloads)](https://github.com/GagaNojka228/Hivox/releases)
[![Windows x64](https://img.shields.io/badge/Windows-10%20%2F%2011%20(x64)-0078D4?style=for-the-badge&logo=windows&logoColor=white)](#скачать-v213)
[![Android](https://img.shields.io/badge/Android-APK-3DDC84?style=for-the-badge&logo=android&logoColor=black)](#скачать-v213)
[![Поддержать проект](https://img.shields.io/badge/Поддержать-DonateX-FF5E5B?style=for-the-badge)](https://donatex.gg/donate/gaganojka228)

[Интерфейс](#-интерфейс) · [Скачать](#-скачать-v213) · [Возможности](#-возможности) · [Протоколы](#-поддерживаемые-протоколы) · [Быстрый старт](#-быстрый-старт) · [SHA-256](#-проверка-целостности-sha-256) · [Поддержать](#-поддержать-проект)

</div>

---

## 🖥️ Интерфейс

| Подключено (телеметрия и график скорости) | Главный экран (список серверов) |
| :---: | :---: |
| [![Hivox Proxy — Подключено](assets/hivox-windows-connected.png)](assets/hivox-windows-connected.png) | [![Hivox Proxy — Главный экран](assets/hivox-windows-main.png)](assets/hivox-windows-main.png) |

---

## 📦 Скачать (v2.1.3)

Актуальные сборки доступны на странице [Releases](https://github.com/GagaNojka228/Hivox/releases/latest).

| Платформа | Файл | Описание | Размер | Скачать |
| :--- | :--- | :--- | :---: | :---: |
| **Windows 10/11 (x64)** | `Hivox-Setup-v2.1.3-win-x64.exe` | Установщик (всё включено) | ~148.7 MB | [Скачать EXE](https://github.com/GagaNojka228/Hivox/releases/download/v2.1.3/Hivox-Setup-v2.1.3-win-x64.exe) |
| **Windows 10/11 (x64)** | `Hivox-Portable-v2.1.3-win-x64.zip` | Портативная версия (без установки) | ~89.9 MB | [Скачать ZIP](https://github.com/GagaNojka228/Hivox/releases/download/v2.1.3/Hivox-Portable-v2.1.3-win-x64.zip) |
| **Android** | `Hivox-v2.1.3-android.apk` | Установочный пакет для смартфона | ~67.8 MB | [Скачать APK](https://github.com/GagaNojka228/Hivox/releases/download/v2.1.3/Hivox-v2.1.3-android.apk) |
| **Checksums** | `SHA256SUMS.txt` | Контрольные суммы файлов | 288 B | [Скачать TXT](https://github.com/GagaNojka228/Hivox/releases/download/v2.1.3/SHA256SUMS.txt) |

---

## ✨ Возможности

- **Два встроенных ядра:** `Xray-core` и `sing-box` уже упакованы в сборку — ничего дополнительно скачивать не нужно.
- **Режимы работы:** системный **Proxy** (HTTP / SOCKS5, без прав администратора) и полноценный **TUN**-режим для всего трафика.
- **Подписки и импорт:** добавление подписок по URL, автообновление по расписанию, массовый импорт ссылок и Clash YAML.
- **Умный список серверов:** поиск в реальном времени, сортировка по пингу и имени, проверка доступности (TCP/ICMP), отображение страны (GeoIP).
- **Встроенная диагностика:** тест утечки DNS (*DNS Leak Test*) и замер скорости (*Speed Test*) прямо через активный прокси.
- **Интерфейс Material 3:** тёмная и светлая темы, график скорости в реальном времени, системный трей и история подключений.

---

## 🛡️ Поддерживаемые протоколы

| Протокол | Поддержка | Ядро |
| :--- | :---: | :--- |
| **VLESS** (Reality / Vision / gRPC / WS) | ✅ | Xray-core / sing-box |
| **VMess** | ✅ | Xray-core / sing-box |
| **Trojan** | ✅ | Xray-core / sing-box |
| **Shadowsocks** | ✅ | Xray-core / sing-box |
| **Hysteria2** | ✅ | sing-box |
| **TUIC** | ✅ | sing-box |

---

## 🚀 Быстрый старт

### Windows (x64)
1. Скачайте **`Hivox-Setup-v2.1.3-win-x64.exe`** и запустите установку (либо распакуйте **`Hivox-Portable-v2.1.3-win-x64.zip`** в любую папку и запустите `Hivox.exe`).
2. Нажмите **`+`**, чтобы добавить ссылку на подписку или отдельный сервер.
3. Выберите сервер из списка и нажмите кнопку подключения.

### Android
1. Скачайте **`Hivox-v2.1.3-android.apk`** на телефон и разрешите установку из браузера / файлового менеджера.
2. Откройте **Hivox**, добавьте подписку или конфигурацию.
3. Нажмите кнопку подключения и подтвердите создание сетевого профиля в системе Android.

---

## 🔐 Проверка целостности (SHA-256)

Контрольные суммы SHA-256 для каждого релиза публикуются в файле `SHA256SUMS.txt` на странице [Releases](https://github.com/GagaNojka228/Hivox/releases/latest).

**Проверка в Windows PowerShell:**
```powershell
Get-FileHash .\Hivox-Setup-v2.1.3-win-x64.exe -Algorithm SHA256
```

<details>
<summary>Показать SHA-256 для v2.1.3</summary>

```text
b88c19626a1efcfaa1e2dfcc9c3d470dd1924ea6a924e7dc56147e268ae25c7c  Hivox-Portable-v2.1.3-win-x64.zip
a27555db16fc026315d4b9e6d7ba60f75c070e64adfdcccda75513f68af2ccd9  Hivox-Setup-v2.1.3-win-x64.exe
6a71f413773cfcb54e7cfff7644549d5205b2cf0ee4a1c9b26ce8e98ed0f3382  Hivox-v2.1.3-android.apk
```

</details>

---

## ❤️ Поддержать проект

Если **Hivox Proxy** оказался полезен, вы можете поддержать разработку и дальнейшие обновления:

[![Поддержать на DonateX](https://img.shields.io/badge/Поддержать%20проект-DonateX-FF5E5B?style=for-the-badge)](https://donatex.gg/donate/gaganojka228)

👉 https://donatex.gg/donate/gaganojka228
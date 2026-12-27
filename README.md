<div align="center">
  <img src="Assets/banner.png" alt="Alien BAT to EXE Studio Pro v4.2 Banner" width="100%" />
</div>

# Alien BAT to EXE Studio Pro v4.2

[![Version](https://img.shields.io/badge/Release-v4.2.0%20Pro%20C%23-00ffaa.svg)](https://github.com/alien-software-development/BatToExeConverterPro/releases/tag/v4.2.0)
[![Platform](https://img.shields.io/badge/Platforms-Windows%20x64%2Fx86%20%7C%20macOS%20arm64%2Fx64%20%7C%20Linux%20x64%2Farm64-00dcff.svg)](https://github.com/alien-software-development/BatToExeConverterPro/releases/latest)
[![Framework](https://img.shields.io/badge/.NET-10%20%2B%20Avalonia%20UI-8b5cf6.svg)](https://github.com/alien-software-development/BatToExeConverterPro)
[![Database](https://img.shields.io/badge/Internal%20Storage-SQLCipher%20%2B%20AES--256--GCM-00ffaa.svg)](https://github.com/alien-software-development/BatToExeConverterPro)

**Cross-Platform C# (.NET 10 + Avalonia UI) Compiler, PHP Protector & Metadata Suite for Windows, macOS, and Linux — 100% Standalone with Zero Installation Required.**

---

## Direct Download Paths (GitHub Release v4.2.0)

| Platform | Architecture | Direct Download Link | SHA-256 Checksum |
| :--- | :--- | :--- | :--- |
| **Windows** | `win-x64` Offline Installer | [BatToExePro_Setup-win-x64.exe](https://github.com/alien-software-development/BatToExeConverterPro/releases/download/v4.2.0/BatToExePro_Setup-win-x64.exe) | [Setup-win-x64.exe.sha256](https://github.com/alien-software-development/BatToExeConverterPro/releases/download/v4.2.0/BatToExePro_Setup-win-x64.exe.sha256) |
| **Windows** | `win-x64` (64-bit Portable) | [BatToExeConverterPro-win-x64.zip](https://github.com/alien-software-development/BatToExeConverterPro/releases/download/v4.2.0/BatToExeConverterPro-win-x64.zip) | [win-x64.zip.sha256](https://github.com/alien-software-development/BatToExeConverterPro/releases/download/v4.2.0/BatToExeConverterPro-win-x64.zip.sha256) |
| **Windows** | `win-x86` (32-bit) | [BatToExeConverterPro-win-x86.zip](https://github.com/alien-software-development/BatToExeConverterPro/releases/download/v4.2.0/BatToExeConverterPro-win-x86.zip) | [win-x86.zip.sha256](https://github.com/alien-software-development/BatToExeConverterPro/releases/download/v4.2.0/BatToExeConverterPro-win-x86.zip.sha256) |
| **macOS** | `osx-arm64` (Apple Silicon) | [BatToExeConverterPro-osx-arm64.zip](https://github.com/alien-software-development/BatToExeConverterPro/releases/download/v4.2.0/BatToExeConverterPro-osx-arm64.zip) | [osx-arm64.zip.sha256](https://github.com/alien-software-development/BatToExeConverterPro/releases/download/v4.2.0/BatToExeConverterPro-osx-arm64.zip.sha256) |
| **macOS** | `osx-x64` (Intel) | [BatToExeConverterPro-osx-x64.zip](https://github.com/alien-software-development/BatToExeConverterPro/releases/download/v4.2.0/BatToExeConverterPro-osx-x64.zip) | [osx-x64.zip.sha256](https://github.com/alien-software-development/BatToExeConverterPro/releases/download/v4.2.0/BatToExeConverterPro-osx-x64.zip.sha256) |
| **Linux** | `linux-x64` (64-bit) | [BatToExeConverterPro-linux-x64.tar.gz](https://github.com/alien-software-development/BatToExeConverterPro/releases/download/v4.2.0/BatToExeConverterPro-linux-x64.tar.gz) | [linux-x64.tar.gz.sha256](https://github.com/alien-software-development/BatToExeConverterPro/releases/download/v4.2.0/BatToExeConverterPro-linux-x64.tar.gz.sha256) |
| **Linux** | `linux-arm64` (ARM64) | [BatToExeConverterPro-linux-arm64.tar.gz](https://github.com/alien-software-development/BatToExeConverterPro/releases/download/v4.2.0/BatToExeConverterPro-linux-arm64.tar.gz) | [linux-arm64.tar.gz.sha256](https://github.com/alien-software-development/BatToExeConverterPro/releases/download/v4.2.0/BatToExeConverterPro-linux-arm64.tar.gz.sha256) |

**Always-Latest Canonical URLs:**
- Windows x64: `https://github.com/alien-software-development/BatToExeConverterPro/releases/latest/download/BatToExeConverterPro-win-x64.zip`
- Windows x86: `https://github.com/alien-software-development/BatToExeConverterPro/releases/latest/download/BatToExeConverterPro-win-x86.zip`
- macOS ARM64: `https://github.com/alien-software-development/BatToExeConverterPro/releases/latest/download/BatToExeConverterPro-osx-arm64.zip`
- macOS Intel: `https://github.com/alien-software-development/BatToExeConverterPro/releases/latest/download/BatToExeConverterPro-osx-x64.zip`
- Linux x64: `https://github.com/alien-software-development/BatToExeConverterPro/releases/latest/download/BatToExeConverterPro-linux-x64.tar.gz`
- Linux ARM64: `https://github.com/alien-software-development/BatToExeConverterPro/releases/latest/download/BatToExeConverterPro-linux-arm64.tar.gz`

---

## Core Pro Features (v4.2)

- **100% Standalone Single-File C# Builds**:
  - Bundles .NET 10 runtime, Avalonia UI, SQLCipher, and all 13 Preset Icons internally — **zero installation required** on Windows (`win-x64`, `win-x86`), macOS (`osx-arm64`, `osx-x64`), and Linux (`linux-x64`, `linux-arm64`).
- **100% Encrypted Internal SQLite Vault (SQLCipher + AES-256-GCM)**:
  - Stores license entitlements, anti-tamper trial state, and security audit history in a hardware-locked encrypted SQLite database (`SQLCipher` full-file encryption + row-level `AES-256-GCM`).
- **Converter Studio with Live Icon Preview & 13 Preset Icons**:
  - Real-time `.ico` preview and 13 high-res cyber icons (including **Database** and **Backup Vault**) properly embedded with Windows BMP DIB + PNG frames and automatic Explorer icon cache refresh.
- **Pro Script Editor & Production Backup Demos**:
  - Line-numbered editor with word wrap, formatting cleanup, live test shell, and ready-to-use demos including **MySQL Database Backup (`mysqldump`)**, **Oracle Live Database Backup (`backup_live_database.bat`)**, and **PostgreSQL Backup (`pg_dump`)**.
- **Paid Pro Tools (Pro Lifetime Exclusive)**:
  - **PHP Code Protector**: Encrypts `.php` scripts with AES-256-CBC + HMAC-SHA256 bound to your **Security Text** so your website runs without error while preventing decryption without the exact Security Text (Drop-In Website mode, Strict Server-Key mode, and Domain Lock).
  - **Universal File Metadata & PE Resource Editor**: Edit timestamps (`Created`, `Modified`, `Accessed`), file attributes, and Win32 PE Version Metadata on `.exe` / `.dll` binaries.
- **Ed25519 Hardware-Locked Licensing & `.alien` License Files**:
  - Activate in seconds by importing a signed `.alien` license file or pasting your Ed25519 key. Client releases contain only the public key — developer signing keys are never shipped publicly.
- **Mandatory GitHub Auto-Updater**:
  - Checks GitHub Releases on startup and enforces verified updates with SHA-256 validation whenever a newer release is published.

---

## Author & Support

**Alien Software Development**
- GitHub Releases: https://github.com/alien-software-development/BatToExeConverterPro/releases
- Website: https://aliensoftwaredevelopment.com
- WhatsApp Support: https://wa.me/8801710978997

<div align="center">
  <img src="Assets/banner.png" alt="Alien BAT to EXE Studio Pro v4.0 Banner" width="100%" />
</div>

# Alien BAT to EXE Studio Pro v4.0

[![Version](https://img.shields.io/badge/Release-v4.0.0%20Pro%20C%23-00ffaa.svg)](https://github.com/alien-software-development/BatToExeConverterPro/releases/tag/v4.0.0)
[![Platform](https://img.shields.io/badge/Platforms-Windows%20x64%2Fx86%20%7C%20macOS%20arm64%2Fx64%20%7C%20Linux%20x64%2Farm64-00dcff.svg)](https://github.com/alien-software-development/BatToExeConverterPro/releases/latest)
[![Framework](https://img.shields.io/badge/.NET-10%20%2B%20Avalonia%20UI-8b5cf6.svg)](https://github.com/alien-software-development/BatToExeConverterPro)

**Cross-Platform C# (.NET 10 + Avalonia UI) Compiler & Armor Suite for Windows, macOS, and Linux.**

---

## Direct Download Paths (GitHub Release v4.0.0)

| Platform | Architecture | Direct Download Link | SHA-256 Checksum |
| :--- | :--- | :--- | :--- |
| **Windows** | `win-x64` (64-bit) | [BatToExeConverterPro-win-x64.zip](https://github.com/alien-software-development/BatToExeConverterPro/releases/download/v4.0.0/BatToExeConverterPro-win-x64.zip) | [win-x64.zip.sha256](https://github.com/alien-software-development/BatToExeConverterPro/releases/download/v4.0.0/BatToExeConverterPro-win-x64.zip.sha256) |
| **Windows** | `win-x86` (32-bit) | [BatToExeConverterPro-win-x86.zip](https://github.com/alien-software-development/BatToExeConverterPro/releases/download/v4.0.0/BatToExeConverterPro-win-x86.zip) | [win-x86.zip.sha256](https://github.com/alien-software-development/BatToExeConverterPro/releases/download/v4.0.0/BatToExeConverterPro-win-x86.zip.sha256) |
| **macOS** | `osx-arm64` (Apple Silicon) | [BatToExeConverterPro-osx-arm64.zip](https://github.com/alien-software-development/BatToExeConverterPro/releases/download/v4.0.0/BatToExeConverterPro-osx-arm64.zip) | [osx-arm64.zip.sha256](https://github.com/alien-software-development/BatToExeConverterPro/releases/download/v4.0.0/BatToExeConverterPro-osx-arm64.zip.sha256) |
| **macOS** | `osx-x64` (Intel) | [BatToExeConverterPro-osx-x64.zip](https://github.com/alien-software-development/BatToExeConverterPro/releases/download/v4.0.0/BatToExeConverterPro-osx-x64.zip) | [osx-x64.zip.sha256](https://github.com/alien-software-development/BatToExeConverterPro/releases/download/v4.0.0/BatToExeConverterPro-osx-x64.zip.sha256) |
| **Linux** | `linux-x64` (64-bit) | [BatToExeConverterPro-linux-x64.tar.gz](https://github.com/alien-software-development/BatToExeConverterPro/releases/download/v4.0.0/BatToExeConverterPro-linux-x64.tar.gz) | [linux-x64.tar.gz.sha256](https://github.com/alien-software-development/BatToExeConverterPro/releases/download/v4.0.0/BatToExeConverterPro-linux-x64.tar.gz.sha256) |
| **Linux** | `linux-arm64` (ARM64) | [BatToExeConverterPro-linux-arm64.tar.gz](https://github.com/alien-software-development/BatToExeConverterPro/releases/download/v4.0.0/BatToExeConverterPro-linux-arm64.tar.gz) | [linux-arm64.tar.gz.sha256](https://github.com/alien-software-development/BatToExeConverterPro/releases/download/v4.0.0/BatToExeConverterPro-linux-arm64.tar.gz.sha256) |

**Always-Latest Canonical URLs:**
- Windows x64: `https://github.com/alien-software-development/BatToExeConverterPro/releases/latest/download/BatToExeConverterPro-win-x64.zip`
- Windows x86: `https://github.com/alien-software-development/BatToExeConverterPro/releases/latest/download/BatToExeConverterPro-win-x86.zip`
- macOS ARM64: `https://github.com/alien-software-development/BatToExeConverterPro/releases/latest/download/BatToExeConverterPro-osx-arm64.zip`
- macOS Intel: `https://github.com/alien-software-development/BatToExeConverterPro/releases/latest/download/BatToExeConverterPro-osx-x64.zip`
- Linux x64: `https://github.com/alien-software-development/BatToExeConverterPro/releases/latest/download/BatToExeConverterPro-linux-x64.tar.gz`
- Linux ARM64: `https://github.com/alien-software-development/BatToExeConverterPro/releases/latest/download/BatToExeConverterPro-linux-arm64.tar.gz`

---

## Core Pro Features

- **Cross-Platform Studio & Multi-Target Output**:
  - Runs natively on Windows (`win-x64`, `win-x86`), macOS (`osx-x64`, `osx-arm64`), and Linux (`linux-x64`, `linux-arm64`).
  - Compiles Windows standalone `.exe` (with custom `.ico`, UAC manifest, and PE metadata), macOS `.app` bundle + `_macOS.zip`, and Linux `.run` executable + `_Linux.tar.gz`.
- **Mandatory GitHub Auto-Updater**:
  - Checks `alien-software-development/BatToExeConverterPro` GitHub Releases on startup.
  - When a newer release is published, the studio locks until the verified update is downloaded and installed.
- **AES-256-CBC Encryption & Batch Armor (Levels 0–4)**:
  - Encrypts scripts with dynamic AES-256-CBC keys and supports safe Batch obfuscation up to **Level 4: Quantum Armor** (16-byte polymorphic XOR + `cmd.exe` execution).
- **Ed25519 Hardware-Locked Licensing**:
  - Client binaries embed only the Ed25519 **public key**; hardware-bound lifetime licenses (`ALIEN-...`) are signed exclusively by the developer's private keygen.

---

## Local Build & Test (Source Workspace)

```powershell
dotnet test tests/BatToExePro.Core.Tests/BatToExePro.Core.Tests.csproj -c Release
powershell -ExecutionPolicy Bypass -File .\build_release.ps1 -Version "4.0.0"
```

---

## Author & Support

**Alien Software Development**
- GitHub Releases: https://github.com/alien-software-development/BatToExeConverterPro/releases
- Website: https://aliensoftwaredevelopment.com
- WhatsApp Support: https://wa.me/8801710978997

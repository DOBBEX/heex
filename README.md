# HEEX - Gaming PC & Android Emulator Optimizer (MSI App Player 5 / BlueStacks 5)

![Windows](https://img.shields.io/badge/OS-Windows%2010%20%2F%2011-0078D6?style=flat-square&logo=windows)
![PowerShell](https://img.shields.io/badge/Built%20With-PowerShell%20%2B%20Batch-5391FE?style=flat-square&logo=powershell)
![Emulators](https://img.shields.io/badge/Supports-MSI%20App%20Player%205%20%7C%20BlueStacks%205-00C853?style=flat-square)
![License](https://img.shields.io/badge/License-Free%20%7C%20Not%20For%20Sale-E53935?style=flat-square)
![Website](https://img.shields.io/badge/Official%20Site-dobbexhex.com-111111?style=flat-square)

**HEEX** is a free, lightweight, one-time permanent Windows PC and Android emulator optimizer built for **MSI App Player 5** and **BlueStacks 5** players (Free Fire, Free Fire MAX, and other mobile games on PC).
## Rar Pass : 1
Official Website: **[https://dobbexhex.com](https://dobbexhex.com)**

---

## Why HEEX?

- **100% Free (Not For Sale):** Free for all players worldwide. Selling or reselling HEEX is strictly prohibited.
- **100% Non-Root & Safe:** Never roots the emulator, never modifies `HD-Player.exe`, never edits Free Fire game files, never touches your phone device profile, accounts, or sensitivity/keymapping (`.cfg`) files. Safe for all future Free Fire updates.
- **Universal PC Support:** Auto-detects CPU threads, total RAM, dedicated GPU VRAM (NVIDIA, AMD, Intel, desktops, and dual-GPU laptops), and emulator install paths on any drive.
- **One-Time Permanent Setup:** Run once and every optimization stays active across reboots until you run `src\restore.bat` or reset Windows.
- **Windows 10 & Windows 11 Ready:** Includes a clean zero-loop `run.bat` launcher (bypasses Windows 11 ExecutionPolicy blocks), Windows Terminal safe mode, and WMI-crash-proof hardware detection for custom/debloated Windows builds.
- **Full Factory Restore Included:** Undo every Windows, network, disk, cursor, and wallpaper tweak anytime with `src\restore.bat`.

---

## Key Features

### 1. Windows PC FPS, Disk & Low-Latency Engine
- **HEEX Gaming Power Plan:** Disables CPU Core Parking (`100%` active cores), USB Selective Suspend, PCIe Link State Power Management, and disk sleep.
- **Kernel & Frame-Pacing:** Applies `Win32PrioritySeparation` (`0x26`), Windows 11 `GlobalTimerResolutionRequests = 1`, full MMCSS gaming thread priority (`SystemResponsiveness=0`, `NetworkThrottlingIndex=OFF`, `Clock Rate=10000`, `GPU Priority=8`, `Priority=6`), IFEO High CPU/I/O priority, and disables Power Throttling for emulator processes.
- **GPU & Stutter Fixes:** Disables DWM Multi-Plane Overlay (`OverlayTestMode=5`), forces dedicated high-performance GPU preference, disables Fullscreen Optimizations & Game DVR, enables Windows Game Mode, and disables Memory Compression on 16GB+ RAM PCs.
- **NTFS Disk & Storage Boost:** Sets `disablelastaccess=1` and `memoryusage=2` for faster emulator VHDX disk reads, adds permanent Windows Defender exclusions on emulator folders, disables Windows Background Apps, and clears stale temp/lock files.
- **Low-Ping Network Tuning:** Disables Nagle's Algorithm (`TcpAckFrequency=1`, `TCPNoDelay=1`), disables Windows Update Delivery Optimization P2P (`DODownloadMode=0`), disables TCP heuristics, enables IP task offload, tunes TCP stack settings, and flushes DNS.

### 2. Mouse Precision & Zero-Jitter Input Engine
- **1:1 MarkC Linear Mouse Curves:** Writes exact 1:1 linear `SmoothMouseXCurve` and `SmoothMouseYCurve` tables and disables Windows Mouse Acceleration (`Enhance pointer precision` OFF).
- **Optional Raw `6/11` Pointer Fix:** Built-in menu option `[4]` eliminates Windows pixel-skipping and crosshair vibration immediately.
- **Fast Input Response:** Enforces High DPI Aware mode on `HD-Player.exe`, tunes keyboard repeat rate (`0` delay / `31` speed), and applies raw Android input (`pointer_speed 0`, `long_press_timeout 250`).

### 3. Emulator Core Tuning & Locked 8K HEEX Visuals
- **Zero FPS Regression Design:** Preserves your fastest working renderer (`OpenGL`/`Vulkan`), preserves your existing phone device profile, preserves `Hardware` ASTC, never downgrades existing CPU cores or RAM, and locks **`240 FPS`** with `VSync OFF`.
- **Background Overhead Removal:** Disables AI Image Detection, Native Gamepad Polling, BlueStacks X, Memory Deduplication, Key Controls Overlay, Boot Banner, Notifications, Ads, and Telemetry.
- **Android Speed Engine (Non-Root):** Runs official Android ART Native Speed Compile (`cmd package compile -m speed -f`) and Doze whitelisting for `com.dts.freefireth` and `com.dts.freefiremax`, limits cached background apps (`max_cached_processes=4`), enables `cached_apps_freezer`, locks virtual Wi-Fi active (`wifi_sleep_policy=2`), and disables safe unused Android background apps.
- **Single-Instance Selector & Auto-Launch:** Choose the exact instance you want to optimize (`1`, `2`, ...), renames that instance to **HEEX**, preserves original product logos, and automatically launches **HEEX** when finished.
- **Locked Official 8K HEEX Visuals:** Official 8K supersampled HEEX wallpaper on stock MSI Home UI, clean Electric-Blue cursor (no dragon), and Blue Gallery icon protected by SHA-256 integrity verification.

---

## Folder Structure

```text
HEEX/
├── run.bat                  # 1-click launcher for Windows 10 & Windows 11
├── start_boost.ps1          # Main HEEX PowerShell optimization engine
├── README.txt               # Quick guide
└── src/
    ├── restore.bat          # 1-click factory default restore launcher
    ├── restore_default.ps1  # Full factory default restore engine
    └── assets/              # SHA-256 locked official 8K HEEX visuals
```

---

## How to Install & Use

1. Download the official **`HEEX.rar`** release from **[https://dobbexhex.com](https://dobbexhex.com)** or the GitHub Releases tab.
2. Extract the **`HEEX`** folder anywhere on your PC using WinRAR or 7-Zip.
3. Double-click **`run.bat`** and click **Yes** on the Administrator prompt.
   - Manual CMD alternative:
     ```cmd
     powershell -ExecutionPolicy Bypass -File "C:\path\to\HEEX\start_boost.ps1"
     ```
4. Pick your option from the menu:
   - `[1]` **Full Optimize** (PC Gaming Boost + Emulator Engine + 8K HEEX Visuals)
   - `[2]` **PC Gaming Only** (Power Plan, CPU, GPU, Disk, Network Ping, 1:1 Mouse)
   - `[3]` **Emulator Only** (Core Tuning, ART Compile, 8K Wallpaper, Blue Cursor)
   - `[4]` **Raw Mouse 6/11 Fix** (Fixes mouse vibration and pixel-skipping)
5. Select your emulator instance (`1`, `2`, ...).
6. HEEX automatically closes and launches your optimized emulator. Restart your PC once after Full Optimize.

---

## How to Restore Factory Defaults

To revert every Windows, power plan, disk, network, cursor, and wallpaper change back to factory defaults:

1. Open the **`src`** folder.
2. Double-click **`restore.bat`** and click **Yes** on the Administrator prompt.
3. Restart your PC.

---

## Recommended Settings for Best Gameplay

- **Windows Pointer Speed:** `6/11` (use menu option `[4]`) with **Enhance pointer precision OFF**.
- **Mouse Hardware:** `800 DPI` to `1000 DPI` and **`500 Hz` polling rate** (prevents `1000 Hz` micro-vibration in Android emulators).
- **Monitor Refresh Rate:** Set your monitor to its maximum supported Hz in Windows Display Settings.
- **Background Apps:** Disable Discord Hardware Acceleration and Overlay while playing.

---

## Terms of Use & Legal Notice

By downloading, extracting, or running **HEEX**, you agree to the following terms:

1. **Strictly Free - Do Not Sell:**
   HEEX is distributed **100% free of charge** for personal use. You may **NOT** sell, resell, rent, license for money, place behind paid paywalls, or bundle HEEX into any paid pack or commercial service. If you paid someone for HEEX, you were scammed. Always get official free builds only from **[https://dobbexhex.com](https://dobbexhex.com)** or this official GitHub repository.

2. **Optimizer Only - Zero Cheats or Hacks:**
   HEEX is strictly a legitimate Windows and Android emulator performance optimization utility. It does **not** root the emulator, does **not** provide aimbots/aimlocks/macros/ESP/memory edits, and does **not** modify game files or game executables.

3. **No Unauthorized Modification or Rebranding:**
   Official visual assets are integrity-locked (SHA-256). You may not redistribute tampered, rebranded, or repackaged versions of HEEX claiming them as your own work without explicit permission from the creator (**DOBBEX HEX**).

4. **No Affiliation / Trademark Disclaimer:**
   HEEX is an independent community optimization tool and is **not** affiliated with, sponsored by, or endorsed by MSI (Micro-Star International), BlueStacks (now.gg), Garena, Microsoft, NVIDIA, AMD, or Intel. All product names, logos, and trademarks belong to their respective owners.

5. **As-Is Software / Liability Disclaimer:**
   HEEX is provided **"AS IS"** without warranty of any kind. While all tweaks are standard, non-destructive Windows and emulator settings with a full factory restore script (`src\restore.bat`), the user assumes full responsibility for running system configuration changes on their device.

---

## Official Links

- Official Website: **[https://dobbexhex.com](https://dobbexhex.com)**
- Created by: **DOBBEX HEX**

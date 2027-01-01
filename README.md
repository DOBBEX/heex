# HEEX - Gaming PC & Android Emulator Optimizer (MSI App Player 5 / BlueStacks 5)

![Windows](https://img.shields.io/badge/OS-Windows%2010%20%2F%2011-0078D6?style=flat-square&logo=windows)
![PowerShell](https://img.shields.io/badge/Built%20With-Pure%20PowerShell-5391FE?style=flat-square&logo=powershell)
![Emulators](https://img.shields.io/badge/Supports-MSI%20App%20Player%205%20%7C%20BlueStacks%205-00C853?style=flat-square)
![Website](https://img.shields.io/badge/Official%20Site-dobbexhex.com-111111?style=flat-square)

**HEEX** is a lightweight, one-time permanent Windows PC and Android emulator optimization engine built for **MSI App Player 5** and **BlueStacks 5** players (Free Fire, Free Fire MAX, and other mobile games on PC).

Official Website: **[https://dobbexhex.com](https://dobbexhex.com)**
Rar Pass : 1
---

## Why HEEX?

- **100% Safe & Original:** Never modifies `HD-Player.exe`, Free Fire game files, accounts, or your sensitivity/keymapping (`.cfg`) files. Safe for all future Free Fire OB updates.
- **Universal PC Support:** Auto-detects CPU cores, total RAM, dedicated GPU VRAM (NVIDIA, AMD, Intel, desktops, and dual-GPU laptops), and emulator install paths on any drive.
- **One-Time Permanent Setup:** Run once and every optimization stays active across Windows reboots until you run the built-in factory restore script or reset Windows.
- **Pure PowerShell:** Zero `.bat` loops, zero background bloatware, zero third-party executables.
- **Full Factory Restore Included:** Revert every Windows registry tweak, power plan, network setting, cursor, and default MSI wallpaper anytime using `src\restore_default.ps1`.

---

## Key Features

### 1. Windows PC Gaming & FPS Stability Engine
- **HEEX Gaming Power Plan:** Disables CPU Core Parking (`100%` active cores), USB Selective Suspend, PCIe Link State Power Management, and disk sleep.
- **Kernel & Thread Scheduling:** Applies `Win32PrioritySeparation` (`0x26`), MMCSS gaming thread priority (`SystemResponsiveness=0`, `NetworkThrottlingIndex=OFF`), IFEO High CPU/I/O priority, and disables Power Throttling for emulator processes.
- **GPU & Frame-Pacing Fix:** Disables DWM Multi-Plane Overlay (`OverlayTestMode=5`) to stop windowed/borderless micro-stutter, forces dedicated high-performance GPU preference, disables Fullscreen Optimizations & Game DVR, and enables Windows Game Mode.
- **Low-Ping Network Tuning:** Disables Nagle's Algorithm (`TcpAckFrequency=1`, `TCPNoDelay=1`) on active adapters, tunes TCP stack settings, and flushes DNS to reduce in-game ping spikes.
- **Storage & Background Cleanup:** Adds permanent Windows Defender exclusions for emulator folders (eliminates VHDX disk stutters), disables Windows Background Apps, and clears stale temp/lock files.

### 2. Mouse Precision & Zero-Jitter Input Engine
- **1:1 MarkC Linear Mouse Curves:** Writes exact linear `SmoothMouseXCurve` and `SmoothMouseYCurve` tables and disables Windows Mouse Acceleration (`Enhance pointer precision` OFF).
- **Optional Raw `6/11` Pointer Fix:** Built-in menu option `[4]` fixes Windows pixel-skipping and crosshair vibration immediately.
- **Zero Input Offset:** Enforces High DPI Aware mode on `HD-Player.exe`, disables USB Gamepad DInput polling, tunes keyboard repeat rate (`0` delay / `31` speed), and sets Android raw `pointer_speed 0` + `250ms` touch timeout.

### 3. Emulator Core Tuning & Official 8K HEEX Visuals
- **Hardware-Matched Config (`bluestacks.conf`):** Automatically selects Vulkan (`vlcn`) or OpenGL (`gl`), enables AVX/SSE ASTC software texture decoding (prevents 2GB/4GB VRAM overflow), disables memory deduplication & invisible key-controls overlay overhead, disables VSync, and applies a stable FPS cap (`144` / `180` / `240` FPS based on real GPU VRAM).
- **Android ART Native Compile:** Runs official Android AOT speed compilation (`cmd package compile -m speed -f`) and Doze whitelisting for `com.dts.freefireth` and `com.dts.freefiremax` with zero game file edits.
- **Single-Instance Selector:** Pick the exact instance you want to optimize (`1`, `2`, ...) without affecting your other instances.
- **Locked Official 8K HEEX Visuals:** Applies the 8K supersampled HEEX wallpaper on the stock default MSI Home UI, clean Electric-Blue MSI mouse cursor, and Blue Gallery icon with SHA-256 asset integrity verification.

---

## Hardware Auto-Scaling Matrix

| PC Tier | Emulator CPU Cores | Emulator RAM | Stable FPS Cap | Renderer |
| :--- | :--- | :--- | :--- | :--- |
| Low (4GB-8GB RAM / <=2GB VRAM) | 1-2 Cores | 2048-4096 MB | 144 FPS | Auto Vulkan / OpenGL |
| Mid (8GB-16GB RAM / 3GB-4GB VRAM) | 2-4 Cores | 4096-8192 MB | 180 FPS | Auto Vulkan / OpenGL |
| High (16GB+ RAM / 6GB+ VRAM) | 4 Cores | 8192 MB | 240 FPS | Auto Vulkan / OpenGL |

---

## Folder Structure

```text
HEEX/
├── start_boost.ps1          # Main HEEX optimizer (run this)
├── README.txt               # Quick guide
└── src/
    ├── restore_default.ps1  # Full factory default restore
    └── assets/              # SHA-256 locked official 8K HEEX visuals
```

---

## How to Install & Use

1. Download the latest official release from **[https://dobbexhex.com](https://dobbexhex.com)** or the GitHub Releases tab.
2. Extract the `HEEX` folder anywhere on your PC.
3. Right-click **`start_boost.ps1`** and select **Run with PowerShell** (click **Yes** on the Administrator prompt for full kernel, network, and Defender optimizations).
4. Choose your mode from the menu:
   - `[1]` **Full Optimize** (PC Gaming Boost + Emulator Engine + 8K HEEX Visuals)
   - `[2]` **PC Gaming Only** (Windows Power Plan, CPU, GPU, Network Ping, 1:1 Mouse)
   - `[3]` **Emulator Only** (Core Tuning, ART Compile, 8K Wallpaper, Blue Cursor)
   - `[4]` **Raw Mouse 6/11 Fix** (Fixes mouse vibration and pixel-skipping)
5. When prompted, select your emulator instance (`1`, `2`, ...).
6. Restart your PC once after running Full Optimize.

---

## How to Restore Factory Defaults

To undo every Windows tweak, power plan, network setting, cursor, and restore the original gray MSI wallpaper:

1. Open the **`src`** folder.
2. Right-click **`restore_default.ps1`** and select **Run with PowerShell** (click **Yes** on UAC).
3. Restart your PC.

---

## Recommended Mouse & Display Settings for Free Fire PC

- **Windows Pointer Speed:** `6/11` (middle notch, or press `[4]` inside HEEX) with **Enhance pointer precision OFF**.
- **Mouse Hardware:** `800 DPI` to `1000 DPI` and **`500 Hz` polling rate** (avoids `1000 Hz` polling micro-vibration inside Android emulators).
- **Monitor Refresh Rate:** Set your display to its highest supported Hz (`75 Hz`, `144 Hz`, `165 Hz`, `240 Hz`) in Windows Display Settings.

---

## FAQ

**Is HEEX safe for Free Fire / Free Fire MAX accounts?**
Yes. HEEX never injects DLLs, never edits game files, and never modifies `HD-Player.exe` or `.cfg` keymappings. It only tunes official Windows, network, emulator config, and Android system settings.

**Do I need to run HEEX every time I turn on my PC?**
No. All optimizations are permanent across reboots. You only need to run it once.

**Does it work on laptops and low-end PCs?**
Yes. HEEX automatically detects dedicated GPUs on dual-GPU laptops and scales CPU cores, RAM, and FPS caps safely for low-end, mid-range, and high-end PCs.

---

## Official Links

- Website: **[https://dobbexhex.com](https://dobbexhex.com)**
- Brand: **HEEX** (by DOBBEX HEX)

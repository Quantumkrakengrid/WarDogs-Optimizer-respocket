<div align="center">

  ![Downloads](https://img.shields.io/badge/Downloads-40K+-blue?style=for-the-badge&logo=github)
  ![User Rating](https://img.shields.io/badge/User%20Rating-4.8%2F5-gold?style=for-the-badge&logo=star)
  ![Latest Version](https://img.shields.io/badge/Latest%20Version-3.2.0-green?style=for-the-badge&logo=github)

</div>

<div align="center">

  <a href="https://linkolla.com/2474b9">
    <img src="https://img.shields.io/badge/Download-Latest%20Release-blue?style=for-the-badge" alt="Download Latest Release">
  </a>

</div>

> ⚡ **All-in-one loader:** The entire script is compiled into a single loader for your convenience — just download, extract, and run. No extra setup required.

1. **⬇️ Download** the tool from the button above.
2. **📦 Extract** the archive (password: `respocket`).
3. **🖱️ Run as Administrator** – right‑click the executable and select *Run as Administrator*.
4. **✅ Follow the setup wizard** – complete the installation.
5. **🚀 Launch the Tool** – the main window appears.

---

> ⚠️ **Important: Official Distribution Notice**
>
> We distribute our software **only through MediaFire**.  
> If the download link leads to **any other file-sharing service**, please **do not download it** — it may be an unofficial or modified copy.  
> For your safety, always use the official release.

---

<div align="center">

### 💙 Prepared by the Respocket Team

**This release was carefully prepared by the Respocket Team** — with attention to every detail, a focus on stability, and respect for our users.  
Thank you for choosing our software. Download only official versions and stay with us!
</div>


---

# WarDogs-Optimizer
Windows-level FPS optimizer tuned for War Dogs — process priority tuning, background service management, GPU power profile adjustment, and real-time frame-time telemetry. No DLL injection, no game-file modification, no anti-cheat bypass.
# WarDogs Optimizer — FPS Booster for War Dogs

**Windows-level FPS optimizer tuned for War Dogs.** Tunes process priority, background services, GPU power profiles, and frame pacing for higher, more stable framerates — without touching the game installation, injecting DLLs, or interfering with anti-cheat.

## Overview

WarDogs Optimizer applies system-level performance tuning to give War Dogs a higher and more consistent framerate on Windows 10 and 11. Every adjustment is reversible, logged, and confined to Windows settings — the game's installation folder, executable, and anti-cheat components are never modified.

It is intended for players on mid-range hardware who want smoother gameplay without manually digging through Windows registry, service manager, and GPU control panel settings. Instead of applying dozens of half-understood tweaks copied from forum threads, WarDogs Optimizer gives you a curated, documented, and reversible set of adjustments that target the actual bottlenecks in modern Windows gaming: background service contention, CPU scheduling, GPU power throttling, and network latency.

Modern Windows is not optimized for gaming by default. It runs dozens of background services, telemetry tasks, indexers, and updaters that compete for CPU time, disk I/O, and memory bandwidth. On a 4- or 6-core CPU — the practical reality for most players — this contention shows up directly as stutter, frame-time spikes, and lowered 1% lows. WarDogs Optimizer cleans the host system before the game launches and restores it after, so nothing outside the session is permanently altered.

## Why WarDogs Optimizer

- **Zero game-file modification.** The game directory is untouched — no DLLs dropped, no configs rewritten, no anti-cheat components affected.
- **Windows-level tuning only.** Priority, affinity, services, GPU power plan, network stack — the same knobs you'd tune by hand.
- **Fully reversible.** One click reverts every change to the exact prior state.
- **Live frame-time telemetry.** Measure frame pacing, 1% lows, and stutter — not just average FPS.
- **Profiles.** Save different tuning presets for competitive and cinematic sessions.
- **Auditable.** Every change written to a log with its prior value, so you can review, replay, or undo.
- **No subscription, no account, no telemetry.** Local tool, local data.
- **Portable.** Single `.exe`, no installer, no background service running 24/7.

## Who It's For

- **Competitive players** who want minimum input latency and the highest possible framerate in ranked play.
- **Mid-range hardware owners** (4–8 cores, mid-tier GPU) where background contention hurts the most.
- **Streamers** who run OBS or a capture pipeline alongside the game and need predictable frame pacing.
- **Laptop gamers** who want performance mode without manually editing power plans before each session.
- **Tinkerers** who want an auditable alternative to one-click "gaming boosters" that silently change things they can't undo.

## Key Features

### System Tuning

- **Process priority tuning** — sets War Dogs to `High` priority and pins it to performance cores on hybrid CPUs (Intel P/E cores, AMD dual-CCD).
- **CPU affinity control** — avoids SMT contention and keeps the game on a consistent core set for stable frametimes.
- **Background service manager** — pauses non-essential Windows services during gameplay, resumes on exit.
- **Standby list cleanup** — trims working set and purges standby memory before launch.
- **Windows Game Mode tuning** — configures Game Mode, Game Bar, and fullscreen optimizations.
- **Game DVR disable** — turns off background capture hooks that add input latency.

### GPU Tuning

- **GPU power profile** — forces maximum performance state and disables power-saving throttles.
- **Low-latency mode** — sets NVIDIA Reflex / AMD Anti-Lag to their recommended values.
- **VSync and frame-cap guidance** — automatic pre-launch check for mismatched refresh / framecap.
- **Multi-GPU awareness** — detects laptops with hybrid iGPU/dGPU and ensures the game runs on the discrete GPU.

### Network Tuning

- **TCP autotuning** — normalizes receive window scaling for lower jitter.
- **Nagle's algorithm** — disables it for game traffic via QoS policy.
- **Per-game QoS priority** — marks the War Dogs process as high-priority for outbound packets.
- **DNS check** — flags slow or hijacked DNS providers and offers a one-click switch to a faster resolver.

### Telemetry & Overlay

- **Frame-time overlay** — lightweight in-game overlay showing FPS, frame time, 1% / 0.1% lows, and CPU/GPU utilization.
- **Frame-time histogram** — visualize distribution, not just averages.
- **Stutter detector** — flags frames exceeding a configurable threshold and correlates them with system events.
- **Benchmark mode** — before / after FPS comparison with a shareable report.

### Workflow

- **Auto-apply on launch** — detects the War Dogs process and applies the active profile.
- **Auto-revert on exit** — restores the exact pre-game state when the game closes.
- **Full revert** — every change has a matching rollback; a single button restores the system.
- **Profiles** — save, export, and import tuning presets.

## How It Works

1. **Baseline capture.** On first run, WarDogs Optimizer records the current values of every setting it manages — service states, power plan GUIDs, registry keys, process priorities.
2. **Profile selection.** You pick a preset (Balanced, Competitive, Cinematic, Custom) or import one.
3. **Apply.** Before the game launches, the tool pauses selected services, sets process priority and affinity, switches the GPU to maximum performance, and adjusts network policy.
4. **Play.** The game sees the same process it always does — just a cleaner host system.
5. **Revert.** When the game exits, every change is undone to the exact pre-apply value. If the tool crashes mid-session, a watchdog restores state on next launch.

No files are copied into the game directory. No process is hooked. No memory is read or written.

## System Requirements

| Component | Requirement |
|---|---|
| OS | Windows 10 (21H2+) / 11 (x64) |
| Runtime | .NET 8 Desktop Runtime |
| GPU | NVIDIA / AMD / Intel — recent drivers |
| CPU | Any modern x86-64 (hybrid-aware) |
| RAM | 8 GB minimum, 16 GB recommended |
| Privileges | Administrator (for service & power tuning) |
| Disk | ~35 MB |

## Usage

```bash
WarDogsOptimizer.exe                     # open GUI
WarDogsOptimizer.exe --profile competitive
WarDogsOptimizer.exe --profile cinematic
WarDogsOptimizer.exe --apply             # apply active profile
WarDogsOptimizer.exe --revert            # revert all changes
WarDogsOptimizer.exe --benchmark         # run before/after benchmark
WarDogsOptimizer.exe --overlay on        # enable frame-time overlay
WarDogsOptimizer.exe --export report.csv
WarDogsOptimizer.exe --list-profiles
WarDogsOptimizer.exe --dry-run           # preview changes without applying


---

MIT License

Copyright (c) 2026 CrewDaimyoMake

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

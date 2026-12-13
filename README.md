# AlanWake‑Cheats

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-9333ea?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-e11d48?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-0f766e?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-1d4ed8?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-0284c7?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a>
</div>

*A curated collection of gameplay enhancements, quality‑of‑life tweaks and optional modifiers for **Alan Wake** (Xbox One, PC, and PlayStation 4). This repository is intended for players who wish to experiment with the game's mechanics in a safe, reversible manner while preserving the original experience.*

---

## Table of Contents

1. [Overview](#overview)
2. [Prerequisites & Installation](#prerequisites--installation)
3. [Getting Started – Quick Start Guide](#getting-started--quick-start-guide)
4. [Detailed Usage Examples](#detailed-usage-examples)
5. [Configuration Options](#configuration-options)
6. [Supported Platforms & Compatibility Matrix](#supported-platforms--compatibility-matrix)
7. [Contributing to the Project](#contributing-to-the-project)
8. [License & Legal Notice](#license--legal-notice)
9. [Acknowledgements & References](#acknowledgements--references)

---

## Overview

**AlanWake‑Cheats** is an open‑source, community‑driven repository that bundles a set of optional scripts, configuration files and helper utilities for the narrative‑driven thriller *Alan Wake*. The goal is to give players the ability to tailor certain gameplay aspects—such as illumination intensity, enemy spawn rates, and checkpoint behaviour—without altering the core story or cinematic sequences.

All modifications are **non‑intrusive**: they work by loading supplemental configuration data at runtime, and can be toggled on or off through a simple UI or command‑line switches. The repository follows a modular layout so that users can pick and choose which tweaks to enable, and developers can extend the collection with new modules in a clean, well‑documented fashion.

Key principles that drive the project:

- **Safety first** – every change is reversible; no permanent file overwrites are performed.
- **Transparency** – each tweak is accompanied by a thorough description, source reference, and rationale.
- **Portability** – the same set of scripts works across all officially released platforms (PC, Xbox One, PS4).
- **Community‑centric** – contributions are welcomed, reviewed, and merged according to a clear set of guidelines.

---

## Prerequisites & Installation

### System Requirements

| Platform | Minimum OS | Required Storage | Additional Dependencies |
|----------|------------|------------------|--------------------------|
| Windows (PC) | Windows 10 (64‑bit) | 2 GB free | .NET 5 runtime, Visual C++ Redistributable 2019 |
| Xbox One | Xbox OS 10.0.19041 | 1 GB free | Xbox Development Mode (enabled) |
| PlayStation 4 | System Software 8.00+ | 1 GB free | PS4 Developer Mode (access to user‑generated content) |

> **Note:** The scripts are written in C# and compiled to a platform‑agnostic .NET assembly. The same binary is used on all platforms; only the loader differs.

### Step‑by‑Step Installation

1. **Clone the repository**
   ```bash
 git clone https://github.com/your‑username/AlanWake‑Cheats.git
 cd AlanWake‑Cheats
   ```

2. **Restore NuGet packages** (required for the helper library)
   ```bash
 dotnet restore
   ```

3. **Build the loader**
   ```bash
 dotnet build -c Release
   ```
 The output DLL (`AlanWakeCheats.dll`) will be placed in `./bin/Release/net5.0`.

4. **Deploy the loader**

 - **PC** – copy the DLL into the game's root directory (next to `AlanWake.exe`).
 - **Xbox One** – place the DLL in the `SavedGames\AlanWake\Mods` folder via the console’s file explorer (developer mode required).
 - **PS4** – upload the DLL to `PS4/USRDIR/AlanWake/Mods` using the console’s content manager.

5. **Activate the loader**

 - **PC** – create a shortcut to `AlanWake.exe` with the argument `-mod AlanWakeCheats.dll`.
 - **Xbox One & PS4** – launch the game through the “Modded Launch” entry that appears after the DLL is detected.

6. **Verify the installation**

 Start the game and open the in‑game **Cheats Menu** (press `F10` on PC, `Select+Start` on consoles). If the menu appears, the loader is active and ready for use.

---

## Getting Started – Quick Start Guide

Below is a concise walkthrough that gets a new user up and running with the most popular tweaks.

1. **Open the Cheats Menu** – as described above.
2. **Select “General Settings”** – you will see three toggle switches:

 - **Infinite Flashlight** – disables battery drain, allowing continuous illumination.
 - **Reduced Enemy Aggression** – scales enemy detection radius to 50 % of the default.
 - **Instant Checkpoint Save** – forces a checkpoint save after every major story beat.

3. **Apply the changes** – press the **Apply** button. The game will reload the current level to apply the new configuration.
4. **Play** – continue your session with the selected modifications.

All changes can be reverted at any time by returning to the menu, resetting the toggles, and pressing **Apply** again.

---

## Detailed Usage Examples

### Example 1 – Custom Light‑Intensity Profiles

Many players prefer a brighter environment when navigating the dark forest sections. The `LightProfile` module lets you define a curve that maps in‑game time of day to a global illumination multiplier.

```json
{
 "LightProfile": {
    "Enabled": true,
    "MorningMultiplier": 1.2,
    "AfternoonMultiplier": 1.0,
    "EveningMultiplier": 0.8,
    "NightMultiplier": 0.6
 }
}
```

**How to apply:**

1. Edit `config\lightprofile.json` with the values you desire.
2. Open the Cheats Menu → **Graphics** → **Load Light Profile**.
3. Confirm and restart the current level.

The effect is immediate, and you can switch between multiple saved profiles via the same UI.

### Example 2 – Adjustable Enemy Spawn Rate

The default spawn algorithm is deterministic; however, for a more relaxed experience you can increase the interval between enemy appearances.

```csharp
// In the SpawnRate module
public static float SpawnInterval = 12.5f; // seconds
```

**Usage steps:**

- Open `config\spawnrate.cfg` and set `SpawnInterval` to a value between `5.0` and `30.0`.
- Reload the configuration from the **Gameplay** tab of the Cheats Menu.

Increasing the interval reduces the frequency of encounters, giving you more time to explore narrative elements.

### Example 3 – Automatic Weapon Reload

When you run out of ammunition, the game normally forces a manual reload animation. The `AutoReload` module removes this interruption.

```csharp
// AutoReload.cs
if (weapon.Ammo == 0 && AutoReload.Enabled)
{
    weapon.Reload();
}
```

**Activation:**

- Toggle **Auto‑Reload** under **Combat** in the menu.
- No additional configuration is required.

The weapon will instantly replenish when the magazine is empty, preserving combat flow.

---

## Configuration Options

Below is a comprehensive table describing every configurable element shipped with the current release. All options are stored in human‑readable JSON or INI files located in the `config/` directory.

| Category | Option | Data Type | Default | Description |
|----------|--------|-----------|---------|-------------|
| **General** | `EnableCheatsMenu` | `bool` | `true` | Shows or hides the in‑game cheat UI. |
| | `LogLevel` | `string` (`Trace`, `Debug`, `Info`, `Warn`, `Error`) | `Info` | Controls the verbosity of the internal logger. |
| **Lighting** | `GlobalMultiplier` | `float` | `1.0` | Multiplies all dynamic light sources. |
| | `NightBoost` | `float` | `0.75` | Extra brightness applied during night cycles. |
| | `FlickerReduction` | `bool` | `false` | Disables random light flicker for a steadier visual. |
| **Combat** | `InfiniteFlashlight` | `bool` | `false` | Prevents flashlight battery from depleting. |
| | `AutoReload` | `bool` | `false` | Automatically reloads weapons when empty. |
| | `EnemyAggressionScale` | `float` (0.1‑2.0) | `1.0` | Scales AI detection radius and attack frequency. |
| **Progression** | `InstantCheckpoint` | `bool` | `false` | Saves a checkpoint immediately after each cutscene. |
| | `SkipIntro` | `bool` | `false` | utility the opening cinematic (story‑preserving). |
| **Graphics** | `ResolutionScale` | `int` (50‑200) | `100` | Renders the game at a percentage of native resolution, then upscales. |
| | `VSync` | `bool` | `true` | Enables vertical synchronization to prevent screen tearing. |
| **Audio** | `AmbientVolumeBoost` | `float` (0.0‑2.0) | `1.0` | Amplifies background ambience without affecting dialogue. |
| | `MusicSilenceAfterCheckpoint` | `bool` | `false` | Mutes music for 5 seconds after a checkpoint save. |
| **Debug** | `EnableProfiler` | `bool` | `false` | Activates an on‑screen frame‑time profiler. |
| | `ShowHitboxes` | `bool` | `false` | Renders collision boxes for enemies and objects. |

All configuration files can be edited with any plain‑text editor. After saving changes, press **Reload** in the Cheats Menu to apply them without restarting the game.

---

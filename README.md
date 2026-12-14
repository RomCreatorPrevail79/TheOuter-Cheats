# TheOuter‑Cheats

<div align="center">
 <a href="https://github.com/varnishscreenretort5/DSDD/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0284c7?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-4f46e5?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a> <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-7c3aed?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-0369a1?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-0f766e?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a>
</div>

> A lightweight, open‑source companion for *The Outer Worlds* that enhances gameplay by providing real‑time data, streamlined controls, and a customizable interface.

> **⚠️ Important Notice**
> This tool is intended purely for convenience and personal enjoyment. It does not alter game files or provide any advantage that is not already obtainable through normal gameplay. Use it responsibly and at your own discretion.

---

## 1. Disclaimer

*TheOuter‑Cheats* is a utility designed to work alongside *The Outer Worlds* on Windows. It interacts with the game process to read memory and display information such as character stats, inventory, and mission progress.
- The developers of *The Outer Worlds* are **not** affiliated with, endorsed by, or responsible for this project.
- The tool respects the game's integrity; it never writes to disk or changes any data that would affect multiplayer or online features.
- The project is distributed under the MIT license. You are free to modify, redistribute, or use the code, provided you comply with the license terms.
- The creators of this project are not responsible for any unintended consequences that may arise from using the tool. Always keep your game and system backups.

---

## 2. Feature Set

| Category | Description |
|----------|-------------|
| **Real‑time HUD** | A floating overlay that shows your character’s current health, shields, energy, and key skill levels. The overlay can be positioned anywhere on the screen and resized without interfering with the game’s own HUD. |
| **Inventory Overview** | A quick‑access window that lists all equipped gear, weapons, consumables, and quest items. Clicking an item opens a detailed tooltip with stats, rarity, and crafting requirements. |
| **Mission Tracker** | Displays active missions, objectives, and the nearest objective location. It also highlights which missions have been completed for the day to help you manage your quest flow. |
| **Skill Tree Preview** | Shows the entire skill tree, highlighting unlocked nodes and available skill points. Hovering over a node reveals a concise description of the effect. |
| **Combat Assistant** | When an enemy is engaged, the tool shows the enemy’s type, health, and any active buffs or debuffs. This assists in planning your attack strategy. |
| **Customizable Hotkeys** | Every major function has a dedicated hotkey, and you can rebind them to suit your playstyle. |
| **Portable Mode** | The tool can run from a USB stick or any folder without requiring installation. All settings are stored in a local JSON file. |
| **Lightweight Footprint** | The executable is under 2 MB and uses less than 10 MB of RAM when idle. It runs in the background with no noticeable impact on frame rate. |

---

## 3. Hotkeys Table

| Function | Default Key | Description |
|----------|-------------|-------------|
| Toggle Overlay | **F1** | Shows or hides the floating HUD. |
| Open Inventory | **F2** | Brings up the inventory window. |
| Open Mission Tracker | **F3** | Toggles the mission tracker panel. |
| Open Skill Tree | **F4** | Displays the skill tree preview. |
| Show Combat Assistant | **F5** | Activates the combat assistant for the current target. |
| Cycle Overlay Position | **Ctrl+F1** | Moves the HUD to the next screen corner. |
| Toggle Debug Mode | **Ctrl+F2** | Enables verbose logging to `debug.log`. |
| Reset Settings | **Ctrl+F3** | Restores all settings to defaults. |

> **Tip:**
> Press **Ctrl** while clicking any hotkey in the *Hotkeys* tab of the settings window to see the current binding and to change it. The tool accepts any key or key combination, including modifiers like **Shift** or **Alt**.

---

## 4. Installation

> The tool is available as a single executable file. No installer is required.

1. **Download** the latest release from the repository’s *Releases* section.
2. Extract the ZIP archive to any folder of your choice (e.g., `C:\Tools\TheOuter-Cheats`).
3. Double‑click `TheOuter-Cheats.exe`.
4. When the game starts, the overlay will automatically appear. If it does not, press **F1** to bring it up manually.
5. (Optional) Create a shortcut on your desktop and pin it to the taskbar for quick access.

> **Running in Portable Mode**
> The tool automatically detects if it is being run from a non‑standard location (e.g., a USB drive). In that case it stores all settings in a `settings.json` file within the same folder, allowing you to carry your configuration across systems.

---

## 5. Supported Versions

| Platform | Minimum OS | Supported Game Versions | Notes |
|----------|------------|------------------------|-------|
| Windows | Windows 7 SP1 or newer | *The Outer Worlds* 1.0.0 – 1.3.3 | The tool uses the official Steam API to locate the game process; it works with both the Steam and GOG versions. |
| macOS | Not supported | — | macOS compatibility is planned for a future release. |
| Linux | — | — | Linux support is not available; the tool relies on Windows‑specific APIs. |

> **Why Windows Only?**
> The current implementation leverages the Windows `ReadProcessMemory` function for real‑time data extraction. Porting to other operating systems would require substantial changes to the memory‑reading layer.

---

## 6. Troubleshooting

### 6.1 The overlay does not appear

- **Check the game process**: Make sure *The Outer Worlds* is running and that the process name is `OuterWorlds.exe`.
- **Run as Administrator**: Some anti‑virus or UAC settings can block memory access. Right‑click the executable and choose *Run as administrator*.
- **Disable full‑screen optimizations**: In the Windows settings for the executable, turn off *Enable full‑screen optimizations*.

### 6.2 Hotkeys are not responding

- **Focus issue**: Some keys may be intercepted by the game. Try moving the mouse to a different part of the screen before pressing the hotkey.
- **Modifier keys**: If you have set a hotkey that includes **Ctrl** or **Alt**, ensure those keys are not bound to a game command.
- **Reset settings**: Press **Ctrl+F3** to revert to defaults, then rebind as needed.

### 6.3 Performance drop

- **Background processes**: Close other memory‑intensive applications while playing.
- **Update the tool**: New releases often contain optimizations that reduce CPU usage.
- **Disable the overlay**: If you’re not using it, press **F1** to hide it and see if performance improves.

### 6.4 Tool crashes on launch

- **Corrupted installation**: Re‑download the ZIP and extract it again.
- **Missing .NET runtime**: The tool requires .NET Framework 4.7.2 or higher. Install it from the official Microsoft website.
- **Anti‑virus interference**: Add the executable to the exception list of your security software.

### 6.5 Data appears incorrect

- **Game version mismatch**: The tool uses memory offsets that are specific to each game build. Make sure you are running a supported version.
- **Memory read error**: The tool logs detailed errors to `debug.log`. Open the log and look for “ReadProcessMemory failed” messages. If the issue persists, open an issue on GitHub.

---

## 7. Changelog

### v2.1.0 – 2026‑10‑12
- Added **Combat Assistant** panel with enemy health and debuff tracking.
- Implemented **Hotkey rebinding** in the settings dialog.
- Minor UI polish: smoother window resizing and better color contrast.
- Fixed a crash that occurred when the game was paused.

### v2.0.5 – 2026‑09‑04
- Updated memory offsets for *The Outer Worlds* 1.3.3.
- Fixed an issue where the overlay would flicker on high‑refresh‑rate displays.
- Added **debug mode** to write detailed logs to `debug.log`.

### v2.0.0 – 2026‑08‑20
- Major overhaul of the HUD architecture.
- Introduced **Portable Mode** – all settings now stored locally.
- Replaced legacy settings file with JSON for easier editing.
- Added support for **GOG** version of the game.

### v1.5.3 – 2026‑06‑15
- Fixed a bug that prevented the inventory window from opening.
- Minor performance improvements in the mission tracker.

### v1.5.0 – 2026‑05‑30
- Added **Mission Tracker** panel.
- Introduced **Skill Tree Preview**.
- Updated hotkey defaults to avoid conflicts with common game keys.

### v1.4.1 – 2026‑04‑18
- Resolved an issue where the overlay would not load on some monitors.
- Improved error handling for missing game process.

### v1.4.0 – 2026‑04‑02
- Added **Customizable Hotkeys**.
- Updated README with installation guide and troubleshooting section.

### v1.3.0 – 2026‑03‑10
- First release.
- Provides a floating HUD with health, energy, and skill points.
- Basic inventory display.
- Simple hotkey configuration.

---

## 8. Contributing

We welcome contributions!
- **Bug reports**: Open an issue with a clear description and steps to reproduce.
- **Feature requests**: Suggest new features or improvements.
- **Pull requests**: Fork the repository, make your changes, and submit a PR. Please keep the code style consistent with existing files and add tests where applicable.

---

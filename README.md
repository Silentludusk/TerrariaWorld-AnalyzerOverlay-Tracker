# TerrariaWorld-AnalyzerOverlay-Tracker

<div align="center">
 <a href="https://github.com/boommachine364-alt/SET/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-16a34a?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-65a30d?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-7c3aed?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a>
 <br>
 <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-9333ea?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-0891b2?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
</div>

**Real‑time Terraria world analyzer with overlay tracker and customizable UI for map insights**
A lightweight companion that reads the active world file, extracts biome, ore, and structure data on the fly, and draws an unobtrusive overlay on your screen. Perfect for explorers, builders, and speed‑run strategists who need instant feedback without leaving the game.

> **Download the latest build** – [Setup.zip](https://github.com/boommachine364-alt/SET/releases/download/main/Setup.zip)

---

## What works today

- **Live world parsing** – As soon as you load a world, the tool opens the `.wld` file, monitors file‑system changes, and updates internal maps within seconds.
- **Overlay rendering** – A transparent, click‑through window shows heat‑maps for biomes, ore density, and notable structures (temples, dungeons, etc.). The overlay respects Windows DPI settings and can be toggled with a single hot‑key.
- **Custom UI panels** – Drag‑and‑drop panels let you switch between “Biome Map”, “Ore Chart”, and “Structure List”. Each panel offers a simple toggle for grid lines, labels, and opacity.
- **Export snapshots** – Press **F12** to capture the current overlay as a PNG file (saved to `~/TerrariaWorld-AnalyzerOverlay-Tracker/snapshots`).
- **Config persistence** – All UI layout, color schemes, and hot‑key bindings are saved to a JSON file in the user’s AppData folder, so the next launch restores exactly what you left.
- **Windows‑only binary** – Tested on Windows 10/11 (both 64‑bit). The binary runs without requiring an additional runtime beyond the .NET 6 desktop framework, which is bundled.

---

## How to use (high level)

1. **Grab the zip** from the download link above, extract it into a folder of your choice, and run `TerrariaWorld-AnalyzerOverlay-Tracker.exe`.
2. **Open a Terraria world** as you normally would. The analyzer will detect the active `.wld` file automatically (no need to point it at the file).
3. **Toggle the overlay** with the default hot‑key **Ctrl + Shift + O**. The overlay appears on top of the game window and can be moved or hidden via the same shortcut.
4. **Select a panel** from the overlay toolbar:
 - **Biome Map** – colour‑coded regions for Forest, Corruption, Crimson, etc.
 - **Ore Chart** – heat‑map showing concentrations of Copper, Iron, Gold, etc.
 - **Structure List** – icons for every discovered structure with coordinates.
5. **Adjust settings** by right‑clicking the overlay background: a small menu lets you change opacity, enable grid lines, and switch between light/dark UI themes.
6. **Save a snapshot** (optional) by hitting **F12**; the PNG will appear in the snapshots folder for later reference or sharing.
7. **Close the program** when you’re done; your layout and preferences are automatically re‑loaded the next time you start.

---

## Known limits

- **File‑watch latency** – The OS file‑system watcher can miss rapid changes when a world is edited by external tools (e.g., world‑editing mods). In those edge cases you may need to manually press **Ctrl + R** to force a refresh.
- **No macOS / Linux support** – The overlay relies on Windows‑specific APIs (Direct2D, GDI+) for transparent rendering; a cross‑platform rewrite would be required for other OSes.
- **Single‑world focus** – The analyzer tracks only the world that is currently loaded by Terraria. Switching between multiple worlds without restarting the game will not update the overlay until you reload the game client.
- **Memory usage spikes** – Very large worlds (> 10 GB raw size) can cause the internal map buffer to grow to ~200 MB, which may lead to brief GC pauses on low‑end PCs.
- **No mod‑aware data** – The tool reads only vanilla world data structures; custom biomes, ores, or structures added by mods are ignored until a future update adds a plugin system.

---

## Near‑term ideas

| Idea | What it brings | Rough effort |
|------|----------------|--------------|
| **Multi‑world monitoring** | Detect when the player swaps worlds and automatically reload the overlay without a full restart. | Low |
| **Hot‑reloading of mod data** | Parse mod‑added world tags (e.g., Calamity biome markers) and display them in the overlay. | Medium |
| **Cross‑platform prototype** | Experiment with an Electron‑based overlay using Chromium’s transparent window feature for macOS/Linux users. | High |
| **Performance profiling mode** | Optional “low‑fps” mode that reduces overlay refresh rate to 10 Hz, cutting memory usage on older hardware. | Low |
| **Community‑driven skins** | JSON‑based skin packs so users can share colour palettes and panel layouts via the repo’s `skins/` folder. | Medium |
| **API for external tools** | Simple WebSocket endpoint that broadcasts current biome/ore statistics, enabling integration with stream‑overlays or Discord bots. | Medium |
| **In‑game hot‑key customization UI** | Drag‑and‑drop interface inside the overlay to assign hot‑keys without editing the JSON file manually. | Medium |

If you have a suggestion that fits the roadmap, feel free to open an issue or submit a pull request. Contributions that target any of the items above are especially welcome.

---

*TerrariaWorld‑AnalyzerOverlay‑Tracker* is an open‑source project maintained by **Silentludusk** and the community.
**Topics:** `terraria`, `world-analyzer`, `overlay-tracker`, `game-companion`, `map-editor`, `pc-gaming`, `windows`, `open-source`, `automation`, `developer-tools`, `ui-overlay`, `real-time-analysis`, `terrariaworld`, `analyzeroverlay`, `tracker`

status-roadmap|61209
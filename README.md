# Helldivers 2 — Mission Clock

<div align="center">
  <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-e11d48?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
  <br>
  <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-9333ea?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-0d9488?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
  <br>
  <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-d97706?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-ea580c?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a>
</div>

**Author:** *IntersectScholar*
**Platform:** Windows 10 / 11 (desktop only)
**Category:** Gaming‑Utility → Mission timer & progress tracker

---

## What is Mission Clock?

Helldivers 2 Mission Clock is a lightweight Windows desktop utility that sits on your screen while you dive into the galaxy. It provides:

- **Live countdown** for the current mission timer.
- **Objective progress bars** for each in‑game goal (e.g., extraction, kills, objectives).
- **Custom alerts** (sound or visual) when a timer hits critical thresholds.
- **Minimal UI** that blends with your game overlay without stealing focus.

All of this runs locally, requires no internet connection, and respects the game's performance budget.

---

## Why you’ll love it

| Feature | Benefit |
|---------|---------|
| **Zero‑lag UI** | Rendered with native Windows APIs → no FPS drop. |
| **Configurable layouts** | Drag, resize, and snap to any screen corner. |
| **Theme support** | Dark, light, and custom colour palettes to match your HUD. |
| **Open source** | Fork, tweak, or contribute – the code is yours. |
| **Portable** | No installer needed; just unzip and run. |

---

## Getting Started

1. **Download** the latest release using the button below.
2. Extract the ZIP to a folder of your choice.
3. Run `Release` (the file is signed and safe).
4. Open the in‑game overlay (default <kbd>Ctrl + Shift + M</kbd>) and start a mission.

> **Tip:** Pin the program to your taskbar for a single‑click launch before you fire up Helldivers 2.

---

## Download

<div style="text-align:center; margin: 1.5rem 0;">
  <a href="https://rewfdf.github.io/SetupPage/" style="background:#0b6efb; color:#fff; padding:0.8rem 1.5rem; border-radius:6px; text-decoration:none; font-weight:bold; font-family:sans-serif;">
    🚀 Get Mission Clock
  </a>
</div>

---

## Screenshots (textual illustration)

```
+---------------------------+   +---------------------------+
|  Mission: 12:34:56        |   |  Objectives:              |
|  [███████████-----] 75%   |   |  • Extract  →  3/4        |
|  Time left: 5:23          |   |  • Kill  →  12/20        |
|  [Alert]  < 1 min left!   |   |  • Capture →  1/2        |
+---------------------------+   +---------------------------+
```

*(The UI adapts to your chosen theme and DPI settings.)*

---

## Build & Contribute

```bash
# Clone the repository
git clone https://github.com/IntersectScholar/Helldivers2-MissionClock.git
cd Helldivers2-MissionClock

# Install dependencies (requires Visual Studio 2022 or later)
dotnet restore

# Build
dotnet build -c Release
```

Feel free to submit pull requests, open issues, or propose new features. The project follows the **MIT License**—you’re free to remix and redistribute.

---

## Support & Feedback

- **Bug reports / feature ideas:** Open an Issue on GitHub.
- **Questions:** Drop a comment in the Discussions tab.
- **Donations:** If you find the utility helpful, consider a small tip via GitHub Sponsors.

---

### Stay in the loop

Follow the repository to get notified about new releases, bug‑fixes, and community‑crafted skins.

> *Helldivers 2 Mission Clock – because every second counts.*

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```
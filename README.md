<div align="center">

<img src="docs/rock-band-arena-launch.jpg" alt="Rock Band Arena launch lineup" width="100%">

# Rock Band Arena

**Rock Band Recomp Collection · v1.0.0**

One Windows launcher for the Rock Band games, running natively on PC through static recompilation.
Pick a game, set your display, instruments, and DLC, and play.

[![Download](https://img.shields.io/badge/Download-v1.0.0-2ea44f?style=for-the-badge)](https://github.com/Bodheenyc/rock-band-arena/releases/latest)
[![Discord](https://img.shields.io/badge/Discord-Join%20the%20Community-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/q36EAdSPdH)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?style=for-the-badge&logo=windows)](#-getting-started)
[![Bring your own game](https://img.shields.io/badge/Game%20files-bring%20your%20own-orange?style=for-the-badge)](#-getting-started)

</div>

---

> [!IMPORTANT]
> **No game files or DLC are included.** Rock Band Arena is the front-end launcher only—users must provide their own Xbox 360 game files and their own DLC. Point each game at your own extracted disc.

> [!NOTE]
> **Status as of December 26, 2026.** Rock Band Arena v1.0.0: **All 6 games are playable.**

---

## 🎮 The games

| Tour stop | Game | Status | Recomp | Import support |
|---|---|---|---|---|
| 01 | **Rock Band** | ✅ Playable | [rock-band-recomp](https://github.com/kelvin-quida/rock-band-recomp) v0.8.0 by kelvin-quida | In-launcher Game & DLC Import (BYO) |
| 02 | **Rock Band 2** | ✅ Playable | RB2Recomp v0.1.1 by ElGuslml | In-launcher Game & DLC Import (BYO) |
| 03 | **The Beatles: Rock Band** | ✅ Playable | TBRBRecomp v0.1.2 by ElGuslml | In-launcher Game & DLC Import (BYO) |
| 04 | **Rock Band 3** | ✅ Playable | RB3Recomp v0.1.0, a custom Rock Band Arena recomp on ReXGlue SDK v0.16.0 | In-launcher Game & DLC Import (BYO) |
| 05 | **LEGO Rock Band** | ✅ Playable | LegoRockBandRecomp v0.1.0, a custom Rock Band Arena recomp on ReXGlue SDK v0.16.0 | In-launcher Game & DLC Import (BYO) |
| 06 | **Green Day: Rock Band** | ✅ Playable | GreenDayRecomp v0.1.0, a custom Rock Band Arena recomp on ReXGlue SDK v0.16.0 | In-launcher Game & DLC Import (BYO) |

Each user supplies their own copy of every game and any DLC they want to use.

Rock Band 1 needs the **USA** Xbox 360 disc (Media ID `7EC7245F`). The Beatles: Rock Band and Green Day: Rock Band were set up from All Regions discs.

---

## ✨ Features

- **One launcher for the collection.** Browse all six playable tour stops and launch the selected game with **Enter**.
- **Import / Setup Game (`M`).** Import each of the six games directly in the launcher. Games that haven't been set up show **Not Imported** and an **Import Game** button. Select it, or press **Enter** or **M**, to open **Import / Setup Game**. Use the native Windows file and folder pickers to choose your game's recompiled `.exe` or game folder and your extracted Xbox 360 disc folder, then click **Save / Apply**. **Reset Path** clears the setup for that game. Press **M** anytime to change an imported game's paths.
- **Display & Ultrawide (`S`).** Set resolution, fullscreen, and ultrawide per game. Rock Band 2 and The Beatles: Rock Band use Vulkan and run at 32:9 ultrawide (5120×1440). Rock Band 3, LEGO Rock Band, and Green Day: Rock Band use Direct3D 12 at 2x internal resolution, with true 32:9 ultrawide (Hor+, not stretched).
- **Frame rates.** Rock Band 2 and The Beatles: Rock Band offer 60, 120, 144, 160, 165, and 240 FPS targets. Rock Band uses Vulkan and is set up for 120 FPS. Rock Band 3, LEGO Rock Band, and Green Day: Rock Band run at 60 FPS.
- **Instruments & Mic (`I`).** Guitar, drums, and vocals. Xbox 360 and CRKD Gibson / Xbox One guitars use their native fret and strum inputs through GameInput. PS3 Rock Band guitar and drum kits work through their Harmonix USB dongles. A PC or USB microphone works for vocals. Rock Band 3, LEGO Rock Band, and Green Day: Rock Band support SDL3 and XInput instruments.
- **DLC Manager (`D`).** Manage your own DLC for the currently selected game. **Browse DLC Folder…** points that game at an existing Xbox 360 DLC folder (for example `00000002`) and reads the packages in place for Rock Band, Rock Band 2, and The Beatles: Rock Band. For Rock Band 3, LEGO Rock Band, and Green Day: Rock Band, it copies those packages into the game's content folder, leaving your originals untouched. **Import DLC Files…** copies selected DLC packages into that game's DLC folder without moving or deleting your original files.
- **Per-game settings.** Open the selected game's own launcher for controls, calibration, settings, and trophies where that game provides one. Rock Band 3, LEGO Rock Band, and Green Day: Rock Band have an in-game Settings overlay on `F1`.
- **Achievements.** Rock Band's launcher has a Trophies tab. The Beatles: Rock Band shows its 50 achievements on `F7`. Green Day: Rock Band shows achievements on `F5`.
- **Update checker.** Rock Band Arena silently checks GitHub Releases on startup and shows a badge in the header when a newer release is available. You can also select **Check for Updates** in **Hotkeys & Info**.
- **Bug reports and diagnostics.** In **Hotkeys & Info**, **Report a Bug** opens a prefilled GitHub issue, and **Copy Diagnostics** copies a summary you can share on Discord. Neither includes personally identifying information.

### Arena hotkeys

| Key | Action |
|---|---|
| `Enter` | Play the selected game, or open **Import / Setup Game** if it hasn't been imported |
| `M` | **Import / Setup Game**: choose the selected game's `.exe` or game folder and extracted Xbox 360 disc folder (all 6 games) |
| `S` | Display & Ultrawide |
| `I` | Instruments & Mic |
| `D` | **DLC Manager** for the selected game: **Browse DLC Folder…** (read in place) or **Import DLC Files…** (copy packages, originals untouched) |
| `G` | Open GitHub |
| `C` | Open Discord |
| `Esc` | Back / Close |
| `Alt+F4` | Quit Rock Band Arena, or return to it from a game |

### In-game hotkeys

| Key | Action |
|---|---|
| `F1` | Open the in-game Settings overlay in Rock Band 3, LEGO Rock Band, and Green Day: Rock Band |
| `F5` | Show achievements in Green Day: Rock Band |
| `F7` | Show achievements in The Beatles: Rock Band |

In a game, `Alt+F4` returns to Rock Band Arena. In Rock Band 2 and The Beatles: Rock Band you can also press **B** on the title screen, then **A**.

---

## 🚀 Getting started

1. Download `RockBandArena-public-release.zip` from [GitHub Releases](https://github.com/Bodheenyc/rock-band-arena/releases/latest).
2. Unzip it anywhere and run `RockBandArena.exe`.
3. Select a game and press **Enter** (or `M`) to open **Import / Setup Game**, pick your game `.exe`/folder and extracted Xbox 360 disc folder, and click **Save / Apply** (no manual `games.json` editing needed).
4. Optional: press `D` (**DLC Manager**) to browse an existing Xbox 360 DLC folder or import DLC packages.
5. Plug in your guitar, drums, controller, or USB mic, check them under **Instruments & Mic** (`I`), and press **Enter** to play.

### Requirements

- Windows 10 or 11, 64-bit
- Your own Xbox 360 disc for each game you want to play
- The Windows recompilation executable (`.exe`) for each game you want to play; the launcher download does not include these
- A guitar, drum kit, microphone, or controller
- Microsoft Edge WebView2 Runtime

---

## ⚠️ Known notes

- Rock Band scans its DLC folder after you press Start; large DLC sets can take a couple of minutes before the menus respond.
- Rock Band 2 and The Beatles: Rock Band currently sign in one profile. Other connected controllers join as guests, so a drum player may need to be the first controller used, or join through Band Quickplay.
- Intro videos can stay 16:9 with side bars on an ultrawide display.
- Very large mixed DLC sets in Rock Band 2 (850+ packages) can cause instability during the song scan.

---

## 🙌 Credits

Rock Band Arena is a launcher around several recompilation projects:

- **[kelvin-quida/rock-band-recomp](https://github.com/kelvin-quida/rock-band-recomp)**: Rock Band
- **ElGuslml**: RB2Recomp (Rock Band 2) and TBRBRecomp (The Beatles: Rock Band).
- **[ihatecompvir/band3_recomp](https://github.com/ihatecompvir/band3_recomp)**: Rock Band 3 hooks used during Rock Band 3 development
- **ReXGlue SDK**: the static recompilation toolkit used by these ports, including Rock Band 3, LEGO Rock Band, and Green Day: Rock Band
- **Rock Band 3, LEGO Rock Band, and Green Day: Rock Band**: custom recomps built for Rock Band Arena

Rock Band, Rock Band 2, Rock Band 3, The Beatles: Rock Band, LEGO Rock Band, and Green Day: Rock Band are trademarks of their respective owners. This project is not affiliated with Harmonix, MTV Games, EA, or Microsoft.

---

## 💬 Discord

Join the community for setup help, instrument configs, and release news: **[Join the Rock Band Arena Discord](https://discord.gg/q36EAdSPdH)**

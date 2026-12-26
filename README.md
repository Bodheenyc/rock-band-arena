<div align="center">

<img src="docs/rock-band-arena-launch.jpg" alt="Rock Band Arena launch lineup" width="100%">

# Rock Band Arena

**Rock Band Recomp Collection**

One Windows launcher for the Rock Band games, running natively on PC through static recompilation.
Pick a game, set your display, instruments, and DLC, and play.

[![Download](https://img.shields.io/badge/Download-coming%20soon-2ea44f?style=for-the-badge)](https://github.com/Bodheenyc/rock-band-arena/releases)
[![Discord](https://img.shields.io/badge/Discord-Join%20the%20Community-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/q36EAdSPdH)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?style=for-the-badge&logo=windows)](#-getting-started)
[![Bring your own game](https://img.shields.io/badge/Game%20files-bring%20your%20own-orange?style=for-the-badge)](#-getting-started)

</div>

---

> [!IMPORTANT]
> **No game files or DLC are included.** Rock Band Arena is the front-end launcher only—users must provide their own Xbox 360 game files and their own DLC. Point each game at your own extracted disc.

> [!NOTE]
> **Status as of December 25, 2026.** Four games are playable. Rock Band 3 is in progress. LEGO Rock Band is planned.

---

## 🎮 The games

| Tour stop | Game | Status | Recomp | DLC support |
|---|---|---|---|---|
| 01 | **Rock Band** | ✅ Playable | [rock-band-recomp](https://github.com/kelvin-quida/rock-band-recomp) v0.8.0 by kelvin-quida | DLC Manager (BYO) |
| 02 | **Rock Band 2** | ✅ Playable | RB2Recomp v0.1.1 by ElGuslml | DLC Manager (BYO) |
| 03 | **The Beatles: Rock Band** | ✅ Playable | TBRBRecomp v0.1.2 by ElGuslml | Base game |
| 04 | **Rock Band 3** | 🛠️ In progress | Built with hooks from [band3_recomp](https://github.com/ihatecompvir/band3_recomp) by ihatecompvir | In progress |
| 05 | **LEGO Rock Band** | 🔜 Coming soon | Planned | Planned |
| 06 | **Green Day: Rock Band** | ✅ Playable | GreenDayRecomp v0.1.0, a custom Rock Band Arena recomp on ReXGlue SDK v0.16.0 | Base game |

Rock Band 1 needs the **USA** Xbox 360 disc (Media ID `7EC7245F`). The Beatles: Rock Band and Green Day: Rock Band were set up from All Regions discs.

---

## ✨ Features

- **One launcher for the collection.** Browse the tour stops, see which games are playable, and launch the selected game with **Enter**.
- **Display & Ultrawide (`S`).** Set resolution, fullscreen, and ultrawide per game. Rock Band 2 and The Beatles: Rock Band run at 5120×1440. Green Day: Rock Band has true 32:9 ultrawide (Hor+, not stretched), controlled from the same menu.
- **High frame rates.** Rock Band 2 and The Beatles: Rock Band offer 60, 120, 144, 160, 165, and 240 FPS targets. Rock Band is set up for 120 FPS.
- **Instruments & Mic (`I`).** Guitar, drums, and vocals. Xbox 360 and CRKD Gibson / Xbox One guitars use their native fret and strum inputs through GameInput. PS3 Rock Band guitar and drum kits work through their Harmonix USB dongles. A PC or USB microphone works for vocals.
- **DLC Manager (`D`).** Point Arena at your own DLC folder to scan and manage your packages. Original DLC files are read in place and left untouched.
- **Per-game settings.** Open the selected game's own launcher for controls, calibration, settings, and trophies where that game provides one. Green Day: Rock Band uses its in-game settings overlay on `F1`.
- **Achievements.** Rock Band's launcher has a Trophies tab. The Beatles: Rock Band shows achievements on `F7`. Green Day: Rock Band shows achievements on `F5`.

### Arena hotkeys

| Key | Action |
|---|---|
| `Enter` | Play the selected game |
| `S` | Display & Ultrawide |
| `I` | Instruments & Mic |
| `D` | DLC Manager |
| `Alt+F4` | Quit |

In a game, `Alt+F4` returns to Rock Band Arena. In Rock Band 2 and The Beatles: Rock Band you can also press **B** on the title screen, then **A**.

---

## 🚀 Getting started

1. Download the launcher from [GitHub Releases](https://github.com/Bodheenyc/rock-band-arena/releases). **The first public release is coming soon.**
2. Unzip it anywhere and run `RockBandArena.exe`.
3. Point each game at your own extracted Xbox 360 disc. In the current development build, these paths are set in `games.json`.
4. Optional: add your own DLC through the **DLC Manager** (`D`).
5. Plug in your guitar, drums, controller, or USB mic, then check them under **Instruments & Mic** (`I`).
6. Select a game and press **Enter**.

### Requirements

- Windows 10 or 11, 64-bit
- Your own Xbox 360 disc for each game you want to play
- A guitar, drum kit, microphone, or controller
- Additional runtime requirements for the public release will be listed with the release.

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
- **[ihatecompvir/band3_recomp](https://github.com/ihatecompvir/band3_recomp)**: Rock Band 3 hooks used while Rock Band 3 is being built
- **ReXGlue SDK**: the static recompilation toolkit used by these ports, including Green Day: Rock Band
- **Green Day: Rock Band**: custom recomp built for Rock Band Arena, following the engine patterns of The Beatles: Rock Band

Rock Band, Rock Band 2, Rock Band 3, The Beatles: Rock Band, LEGO Rock Band, and Green Day: Rock Band are trademarks of their respective owners. This project is not affiliated with Harmonix, MTV Games, EA, or Microsoft.

---

## 💬 Discord

Join the community for setup help, instrument configs, and release news: **[Join the Rock Band Arena Discord](https://discord.gg/q36EAdSPdH)**

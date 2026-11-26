# 🌌 Aether Runner (Android & Web)

**Aether Runner** is a fast-paced 2D precision platformer now available natively on **Android** as well as the **Web**. Navigate **1,200 unique levels** across three difficulty modes, master tight aerial movement, and carry your progress seamlessly between Android and desktop using the built-in portable Save Code system.

## ✨ Features

* **Android & Web Support:** Play natively on Android devices via APK or directly in any modern desktop/mobile web browser with zero external dependencies.
* **1,200 Levels Across 3 Difficulties:** Play through **400 stages** each in **Easy**, **Normal**, and **Hard** modes, organized into 8 distinct themed chapters (*Sky Sanctuary* through *Aether Core*).
* **Fluid Movement & Platforming Mechanics:** Chain together double jumps, wall slides, wall kicks, and spring-loaded bounce pads.
* **Dynamic Obstacles & Stage Archetypes:**
  * Moving horizontal and vertical elevator platforms
  * Shattering glass blocks (Stages 301–400)
  * Rhythmic laser gates & spike traps
  * Anti-gravity inversion zones, high-energy bumpers, and paired teleportation portals
* **Cross-Platform Save Code System (`AETHER-...`):** Export your unlocked stages, completed levels, and collected Aether Gems on Android and import them on Web (or vice versa) with a single copy-paste.
* **Tuned Mobile Touch & Keyboard Controls:** Responsive multi-touch controls with live double-jump charge indicators for Android/touchscreens, plus full keyboard support on desktop.
* **Synthesized Retro Audio:** Built-in procedural audio engine with jump, gem, portal, checkpoint, and victory sound effects.

## 🎮 Controls

| Action | Android / Touch | Keyboard (Web) |
| :--- | :--- | :--- |
| **Move Left / Right** | On-screen `◀` / `▶` pads | `A` / `D` or `◀` / `▶` |
| **Jump / Double Jump / Wall Kick** | On-screen `JUMP` button | `W`, `▲`, or `Space` |
| **Restart Stage** | On-screen `↻` button | `R` |
| **Save & Pause Menu** | Top HUD `Save / Menu` button | `Esc` |

## 📲 Installation & Quick Start

### Android (APK)
1. Download the latest `AetherRunner.apk` from the [**Releases**](../../releases) tab.
2. Open the downloaded `.apk` file on your Android device (enable *Install from Unknown Sources* if prompted).
3. Launch **Aether Runner** and start playing offline anytime!

### Web / Browser
1. Download `aether_runner_2d_platformer.html` from the repository or [**Releases**](../../releases) tab.
2. Open `aether_runner_2d_platformer.html` in Chrome, Firefox, Edge, or Safari—no server or setup required.

## 💾 Cross-Platform Save Code System

Because **Aether Runner** requires no online account, your entire 1,200-level progression is stored in a portable `AETHER-...` text code:

1. Tap **Save / Menu** in the top-right HUD during gameplay.
2. Tap **Copy Save Code** to copy your progress string to your clipboard.
3. Paste that code into the startup prompt on either your **Android app** or **Web browser** and tap **Load Save & Continue**.

## 🛠️ Tech Stack

* **Platforms:** Android (APK) & HTML5 `<canvas>` / JavaScript
* **UI & Styling:** Responsive Glassmorphism HUD & Multi-Touch Overlay
* **Audio:** Procedural Web Audio API Sound Synthesizer

# 🌌 Aether Runner

**Aether Runner** is a fast-paced, single-file 2D precision platformer built with HTML5 Canvas, vanilla JavaScript, and Tailwind CSS. Navigate **1,200 unique levels** across three difficulty modes, master tight aerial movement, and carry your progress anywhere using the built-in portable Save Code system.

---

## ✨ Features

- **1,200 Levels Across 3 Difficulties:** Play through **400 stages** each in **Easy**, **Normal**, and **Hard** modes, organized into 8 distinct themed chapters (*Sky Sanctuary* through *Aether Core*).
- **Fluid Movement & Platforming Mechanics:** Chain together double jumps, wall slides, wall kicks, and spring-loaded bounce pads.
- **Dynamic Obstacles & Stage Archetypes:**
  - Moving horizontal and vertical elevator platforms
  - Shattering glass blocks (Stages 301–400)
  - Rhythmic laser gates & spike traps
  - Anti-gravity inversion zones, high-energy bumpers, and paired teleportation portals
- **Portable Save Code System (`AETHER-...`):** Export and import your unlocked stages, completed levels, and collected Aether Gems anytime without needing an account or backend database.
- **Desktop & Mobile Ready:** Full keyboard support plus a toggleable multi-touch on-screen control pad with live double-jump charge indicators.
- **Zero-Dependency Retro Audio:** Built-in Web Audio API synthesizer for jump, gem, portal, checkpoint, and victory sound effects.

---

## 🎮 Controls

| Action | Keyboard | Mobile / Touch |
| :--- | :--- | :--- |
| **Move Left / Right** | `A` / `D` or `◀` / `▶` | On-screen `◀` / `▶` buttons |
| **Jump / Double Jump / Wall Kick** | `W`, `▲`, or `Space` | On-screen `JUMP` button |
| **Restart Stage** | `R` | On-screen `↻` button |
| **Save & Pause Menu** | `Esc` | Top HUD `Save / Menu` button |

---

## 🚀 Quick Start

1. **Clone or Download:** Download `aether_runner_2d_platformer.html` directly or clone this repository:
   ```bash
   git clone https://github.com/your-username/aether-runner.git
   ```
2. **Launch:** Open `aether_runner_2d_platformer.html` in any modern desktop or mobile web browser. No build tools, local server, or external dependencies are required.

---

## 💾 How the Save Code System Works

Because **Aether Runner** runs completely self-contained in a single HTML file, your progress is serialized into a compact, copy-pasteable `AETHER-...` string:
1. Click **Save / Menu** in the top-right HUD (or press `Esc`) during gameplay.
2. Click **Copy Save Code** to copy your progress string to your clipboard.
3. Next time you open the game, paste your code into the startup prompt and click **Load Save & Continue**.

---

## 🛠️ Tech Stack

- **Rendering & Physics:** HTML5 `<canvas>` & custom 2D AABB/platform physics engine
- **UI & Styling:** Tailwind CSS (via CDN) & custom glassmorphism panels
- **Audio:** Web Audio API procedural sound synthesizer

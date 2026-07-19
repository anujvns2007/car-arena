# 🏎️ Neon Arena — Kids Edition!

A colorful, cheerful 3D arena game built with **Three.js** — drive your car, collect rainbow stars, dodge funny robot bots, and chase the highest score! Perfect for kids ages 5–10.

![Stack](https://img.shields.io/badge/Stack-Three.js--CDN-blue)
![Platform](https://img.shields.io/badge/Platform-Browser-green)
![Kid--Friendly](https://img.shields.io/badge/Kid%20Friendly-Yes-brightgreen)

---

## 🚀 How to Play

### Quick Start

1. **Open** `index.html` in any modern browser (Chrome, Firefox, Edge, Safari).
   - The easiest way: double-click the file from your file explorer.
   - Or run a quick local server:
     ```bash
     python3 -m http.server 8000
     # Then open http://localhost:8000
     ```
2. **Pick your car color** — click one of the 6 colorful swatches.
3. **Name your car** — type a name (default: "Racer").
4. Click **Start Game!** and you're in! 🎮

### Controls

| Key | Action |
|---|---|
| **`W`** / **`↑`** | Move forward |
| **`S`** / **`↓`** | Move backward |
| **`A`** / **`←`** | Strafe left |
| **`D`** / **`→`** | Strafe right |
| **`Q`** | Rotate camera left |
| **`E`** | Rotate camera right |

### Game Rules

- **⭐ Collect rainbow stars** — each one gives you **+10 points** with a cheerful "ding!"
- **🤖 Avoid funny robot bots** — they spawn at the arena edge and chase you. Each hit costs **1 life**.
- **❤️ You start with 3 lives**. When they all run out → Game Over.
- **🌟 First 15 seconds are safe** — no enemies at all! Just collect stars and learn to drive.
- **⏱️ It gets harder over time** — enemies spawn faster and move quicker.
- **🎊 Confetti bursts** at every 50-point milestone!
- **🏆 Goal:** Survive, collect stars, and beat your high score!

---

## ✨ Kid-Friendly Features

### Visual
- 🚗 **Race car** built from 3D primitives (body, cabin, spinning wheels, headlights, taillights, underglow)
- 🌈 **Rainbow stars** that bob, spin, and cycle colors
- 🤖 **Funny robot enemies** with bobbing/wobbling animation, glowing antenna, and cute eyes
- ☀️ **Bright cheerful palette** — sky blue background, grass green ground, orange arena border, fluffy clouds
- 🎊 **Confetti celebrations** at score milestones

### Audio
- 🔊 **Sound effects** — collect "ding!", hit "bonk", game over melody, spawn pop
- 🎵 **Background music** — cute repeating melody (toggle with 🔊 button)

### Gameplay
- ⏰ **15-second grace period** — no enemies at first, just fun star collecting
- 🗺️ **Mini-map radar** — see where enemies and stars are (top-right corner)
- 💬 **Funny taunts** — enemies say silly things like "Boop! 👆" when they hit you
- 📝 **Floating score popups** — "+10 ✨" floats up when you collect a star
- 📳 **Screen shake** on enemy hit (gentle, kid-safe)

### Personalization
- 🎨 **Car color picker** — choose from 6 colors (blue, red, green, purple, orange, pink)
- ✏️ **Car name input** — name your car and see the name float above it
- 🏅 **Achievement badges** on game over:
  - 🌟 **Star Collector** (collected 10+ stars)
  - 🏎️ **Speed Racer** (survived 30+ seconds)
  - 🛡️ **Ninja Dodger** (dodged 5+ enemies)
  - 🔥 **High Roller** (score 100+)

### Game Over Dashboard
- ⭐ Stars collected
- ⏱️ Time played
- 🤖 Enemies dodged
- 🏅 Badges earned

---

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| 3D Engine | Three.js v0.160.0 (CDN) |
| Language | Vanilla JavaScript (ES6+) |
| Audio | Web Audio API (procedural — no external files) |
| Build | None — single `index.html`, zero dependencies |
| Rendering | WebGL with PCF soft shadows |

---

## 📁 Project Structure

```
game_arena/
├── index.html              # Entire game (HTML + CSS + JS)
├── README.md               # This file
└── IMPROVEMENT_PLAN.md     # Kid-friendly improvement plan
```

One file, no build step, no `npm install`.

---

## 💡 Tips for Kids

- 🌟 Spend the first 15 seconds collecting as many stars as possible — no enemies yet!
- 🗺️ Check the mini-map to see where the next star is hiding
- 🏎️ Stay near the center — enemies always spawn at the edges
- 🎵 Press the 🔊 button if you want to turn the music on or off
- 😄 Don't worry about the robots — they're silly, not scary!

---

## 🎨 Credits

Built with [Three.js](https://threejs.org/) — a free, open-source 3D library for JavaScript. All sounds are procedurally generated with the Web Audio API — no external audio files needed.
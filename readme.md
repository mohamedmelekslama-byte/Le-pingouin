# 🐧 Le pingouin prend la page ! – Ping'u Adventures

**Le pingouin prend la page !** is a browser-based 2D platformer and underwater adventure game built entirely with pure HTML, CSS, and vanilla JavaScript. 

In this creative meta-platformer, **the HTML webpage itself is the terrain**: semantic HTML tags (`<p>`, `<li>`, `<input>`, `<button>`, `<article>`, `<footer>`, `<nav>`, etc.) act as solid platforms, walls, and floors that Ping'u must traverse across **34 distinct stages** to reach the final flag!

---

## ✨ Features

- **HTML-as-Terrain Concept:** Jump across real DOM elements styled as platforms, pipes, clouds, buildings, sand pyramids, and ice blocks.
- **34 Diverse Stages:** Progress through a massive `75,200px`-wide world featuring themes inspired by classic platformers (Prairies, Deserts, Ice Worlds, Poison Mushrooms, Wind Worlds, Sky Coins, New Donk City, and Bowser's Castle).
- **Two Distinct Gameplay Modes:**
  - **Stages 1–27 (Platforming):** Run, jump, double-jump, stomp on enemies, hit `[?]` blocks, and use warp pipes (`↓`) to skip ahead.
  - **Stages 28–34 (Underwater Swimming):** Dive into the abyss! Swim in 360 degrees, eat fish for combo points, collect air bubbles (`🫧`) to manage your oxygen meter, and dodge sharks, pufferfish, orcas, squids, and underwater mines.
- **Wonder Flowers (`🌼`) & Power-Ups:**
  - **🛡️ Shield:** Temporary invincibility.
  - **⚡ Speed:** Boosted movement speed.
  - **💖 Extra Life & 🌙 Power Moons:** Gain extra hearts (up to 7) and bonus points.
  - **🌼 Wonder Effects:** Trigger lunar gravity, rainbow rush, gold rain, or make all enemies dance harmlessly.
- **3 Difficulty Modes:** Choose between **Facile** (Easy - 5 lives, slower enemies), **Normal** (3 lives), and **Difficile** (Hard - 2 lives, faster enemies).
- **Zero Dependencies:** Single-file architecture (`Le_pingouin_prend_la_page_____Ping_u_Adventures.html`) requiring no build tools, external assets, or internet connection.

---

## 🎮 Controls

### On Land (Stages 1–27)
| Key | Action |
| :--- | :--- |
| `←` / `→` | Move left / right |
| `↑` or `Space` | Jump (press again in mid-air to **Double Jump**) |
| `↓` | Enter Warp Pipes (when standing on a purple warp pipe) |

### Underwater (Stages 28–34)
| Key | Action |
| :--- | :--- |
| `←` / `→` / `↑` / `↓` | Swim freely in all directions |
| Surface / `🫧` | Replenish oxygen (`Air` gauge) |

---

## 🚀 How to Run

1. Download or clone the repository containing `Le_pingouin_prend_la_page_____Ping_u_Adventures.html`.
2. Double-click the `.html` file to open it directly in any modern web browser (Chrome, Firefox, Edge, Safari).
3. Select your difficulty level and click **Jouer** to start!

---

## 🛠️ Technical Overview

- **Rendering & Physics:** Uses DOM manipulation (`offsetLeft`, `offsetTop`, `CSS transforms`) paired with a custom `requestAnimationFrame` physics loop for AABB collision detection, gravity, slippery ice friction (Stage 26), wind resistance (Stage 17), and fluid underwater drag.
- **Camera Tracking:** Smoothly follows Ping'u across the `75,200px` horizontal canvas using native `window.scrollTo()`.
- **Procedural & Hand-Crafted Levels:** Stages 1–28 are handcrafted directly in the HTML markup, while Stages 29–34 dynamically generate underwater obstacles, currents, and sea creatures via a seeded pseudo-random generator (`genSwim`).

---

## 📜 License

This project is open-source and free to use, modify, and share.
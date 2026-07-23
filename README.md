# 🌾 Pixel Acres - Enhanced Indie Edition

A lightweight, retro-inspired 2D farming simulator built entirely with HTML5 Canvas, CSS3, and Vanilla JavaScript. No external dependencies or build tools required—just open and play!

---

## 🎮 Game Overview

In **Pixel Acres**, you take on the role of a pixel farmer managing your own agricultural field. Till raw grass, plant wheat seeds, water your crops, watch them develop through 4 visual growth stages with realistic ambient animations, and harvest your crops to grow your agricultural fortune!

---

## ✨ Features

* **Zero External Dependencies**: Pure Vanilla JS & HTML5 Canvas. Runs instantly in any modern web browser.
* **4-Stage Dynamic Crop Lifecycle**:
  1. **Seed Stage**: Freshly sown seeds in soil.
  2. **Sprout Stage**: Young green leaves emerging from the ground.
  3. **Growth Stage**: Lush, full green stalks maturing in the sun.
  4. **Mature Stage**: Fully ripe golden wheat with ambient wind-sway animation, ready for harvest.
* **Interactive Toolset**:
  * ⛏️ **Hoe**: Till grass plots into farmable soil.
  * 🌱 **Seeds ($10)**: Purchase and sow golden wheat seeds into tilled soil.
  * 💧 **Water**: Irrigate soil to initiate and accelerate crop growth.
  * 🌾 **Scythe**: Harvest mature wheat to earn **$25 Gold** (+$15 net profit per plot).
* **Detailed Animated Player Character**:
  * Dynamic leg walking animations and torso bobbing.
  * Direction-facing sprite orientation (left/right).
  * Detailed straw hat with band, flannel shirt, denim overalls, and utility belt.
* **Real-time HUD & UI**: Live tracking of current Gold, total Harvest count, and active tool selection.

---

## 🚀 How to Run

Since **Pixel Acres** is completely self-contained in a single `index.html` file, launching it is quick and easy:

### Option 1: Direct File Open
1. Download or clone this repository.
2. Double-click `index.html` (or right-click and open with your preferred web browser).

### Option 2: Local HTTP Server (Optional)
If running via a local web server (e.g., VS Code Live Server or Python):
```bash
# Using Python 3
python -m http.server 8000

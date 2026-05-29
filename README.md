# 🎮 Pro Helper - CS 1.6 AMXX Plugin

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com/godofop555-rgb/pro-helper-.plugin-cs-1.6/releases)
[![AMXX](https://img.shields.io/badge/AMXX-1.8.2+-orange.svg)](https://www.amxmodx.org/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Downloads](https://img.shields.io/github/downloads/godofop555-rgb/pro-helper-.plugin-cs-1.6/total.svg)](https://github.com/godofop555-rgb/pro-helper-.plugin-cs-1.6/releases)

> **Legit CS 1.6 plugin for comfortable gameplay — no cheats, pure quality of life**

---

## 📸 Screenshots

![Menu](screenshots/menu.png)
![Gameplay](screenshots/gameplay.png)

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🎯 Static Crosshair | Fixed center dot, customizable size & RGB color |
| ⏱️ Bomb Timer | Real-time countdown until C4 explosion |
| 📊 HUD Indicator | Always visible HP, Armor & Ammo |
| 💣 Grenade Menu | Quick buy HE, Flash, Smoke via chat commands |
| 🎨 Full Customization | Interactive menu `/helper` for all settings |

---

## 📥 Installation

### Quick Install:
1. Download [ZIP archive](https://github.com/godofop555-rgb/pro-helper-.plugin-cs-1.6/releases/latest)
2. Extract to `cstrike/` folder
3. Add to `cstrike/addons/amxmodx/configs/plugins.ini`:
4. 
---

## 🎮 Commands

| Command | Action |
|---------|--------|
| `/helper` | Open settings menu |
| `/menu` | Same as /helper |
| `/he` | Buy HE Grenade ($300) |
| `/flash` | Buy Flashbang ($200) |
| `/smoke` | Buy Smoke Grenade ($300) |

---

## ⚙️ Configuration

Edit `cstrike/addons/amxmodx/configs/helper.cfg`:

```cfg
// Main settings
helper_enabled 1          // Enable/disable plugin
helper_cross_enabled 1    // Static crosshair
helper_hud_enabled 1      // HUD display
helper_timer_enabled 1    // Bomb timer

// Crosshair color (RGB 0-255)
helper_cross_color_r 0
helper_cross_color_g 255
helper_cross_color_b 0

// Crosshair size (2-10)
helper_cross_size 4

// HUD position (0.0-1.0)
helper_hud_pos_x 0.02
helper_hud_pos_y 0.85

// Timer position
helper_timer_pos_x 0.5
helper_timer_pos_y 0.05

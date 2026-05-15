# Spectra-Game
https://github.com/user-attachments/assets/a70d21ac-c9e4-4177-b1bd-b0d9e3ae99dc

# 🎮 Spectra Arcade Game

A fast-paced arcade-style browser game where players navigate an energy field, dodge obstacles, collect coins, unlock power-ups, and survive as long as possible.

## ✨ Features
- 🚀 Smooth arcade gameplay
- 🟣 Dynamic level progression
- 🪙 Coin collection system
- ❤️ 3-life system
- 🛡 Shield power-up
- ⏳ Slow-motion power-up
- ➕ Extra life bonus
- 🌌 Animated star background
- 🔥 Combo score multiplier
- ⏸ Pause / Resume support
- 🎯 Keyboard + Mouse controls

## 🎮 Controls

| Action | Control |
|----------|----------|
| Jump / Move Up | Mouse Click |
| Jump / Move Up | Spacebar |
| Pause | Pause Button |
| Restart | Restart Button |

## 🕹 Gameplay
Navigate through the energy field and survive by avoiding incoming obstacles.

- Pass obstacles → Gain score
- Collect coins → Earn bonus points
- Chain coin pickups → Combo multiplier
- Use powerups strategically
- Difficulty increases every level

## ⚡ Power-Ups

| Power-Up | Effect |
|-----------|---------|
| Shield | Protects from one collision |
| Slow | Slows obstacle movement |
| Life | Restores lost life |

## 📈 Level System
Game difficulty increases automatically:

- Faster obstacle speed
- Smaller gaps
- Higher challenge

Level Formula:

```js
Level = Math.floor(score / 200) + 1
```

## 🎨 Game Stack

```text
HTML5 Canvas
CSS3
Vanilla JavaScript
```

## 📂 Project Structure

```text
spectra/
│
├── index.html
├── style.css
├── game.js
└── README.md
```

## 🚀 Run Locally

```bash
git clone https://github.com/yourusername/spectra.git

cd spectra

Open index.html in browser
```

## 🌟 Future Ideas

- Multiplayer mode
- Boss battles
- Character skins
- Shop system
- Online leaderboard
- Mobile controls
- Sound effects

## 🏆 Objective

Survive.

Collect.

Level up.

Beat your high score.

---

Made with 💜 for **Spectra**

# Retro City Racer - Hand Control 🏎️

## Overview

**Retro City Racer** is a browser-based retro-style racing game controlled entirely by hand gestures using your webcam. Navigate your car through a city street, avoiding obstacles like trash cans, open manholes, and oil spills — all without touching your keyboard!

## 🎮 Gameplay

Drive your car down an endless city road and dodge obstacles to rack up the highest score possible. The game features:

- **Hand-gesture steering** via webcam (MediaPipe Hands)
- **Retro pixel-art aesthetic** with parallax scrolling buildings and trees
- **Emoji-based graphics** for car (🏎️), obstacles (🗑️ 🕳️ 🛢️), and scenery (🌳)
- **Progressive difficulty** — obstacles start appearing after 10 seconds

## 🕹️ Controls

| Action | Gesture |
|--------|---------|
| **Turn Left** | Left hand down + Right hand up |
| **Turn Right** | Left hand up + Right hand down |
| **Go Straight** | Both hands at the same height |

The game uses the vertical position (Y-axis) difference between your two hands to determine steering direction and intensity.

## 🚀 Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Edge)
- A working webcam
- Internet connection (for loading MediaPipe libraries via CDN)

### Installation

1. Clone the repository:

   git clone https://github.com/yourusername/retro-city-racer.git
   cd retro-city-racer

2. Open index.html in your browser:

   open index.html

   Or serve it with any local HTTP server:

   npx serve .

3. Click START RACE, allow camera access, and play!

## 🏗️ Tech Stack

- **HTML5 Canvas** — Game rendering
- **Vanilla JavaScript** — Game logic and loop
- **MediaPipe Hands** — Real-time hand tracking
- **MediaPipe Camera Utils** — Webcam stream handling
- **MediaPipe Drawing Utils** — Hand landmark visualization

## 📁 Project Structure

retro-city-racer/
├── index.html    # Single-file game (HTML + CSS + JS)
└── README.md     # This file

## 🎯 Game Mechanics

| Feature | Details |
|---------|---------|
| **Scoring** | Score increases with distance traveled (1 point per 0.1 km) |
| **Obstacles** | Randomly spawned after a 10-second grace period |
| **Collision** | Any contact with an obstacle ends the game |
| **Road boundaries** | Car is constrained within the road edges |
| **Hand mirroring** | Camera feed is mirrored for intuitive control |

## ⚙️ Configuration

Key parameters can be adjusted in the source code:

| Variable | Default | Description |
|----------|---------|-------------|
| FIRST_OBSTACLE_DELAY | 10 (seconds) | Time before obstacles start spawning |
| car.speed | 5 | Scroll speed of the road |
| steeringSensitivity | 15 | How responsive steering feels |
| Obstacle spawn rate | 0.008 | Probability per frame of a new obstacle |

## 🌐 Browser Compatibility

| Browser | Supported |
|---------|-----------|
| Chrome 80+ | ✅ |
| Firefox 75+ | ✅ |
| Edge 80+ | ✅ |
| Safari 14+ | ⚠️ (webcam permissions may vary) |

## 📄 License

This project is open source. Feel free to use, modify, and distribute.

## 🤝 Contributing

Contributions are welcome! Feel free to open issues or submit pull requests for:

- New obstacle types
- Power-ups and speed boosts
- Mobile touch controls
- Sound effects and music
- High score persistence

---

**Have fun racing!** 🏁

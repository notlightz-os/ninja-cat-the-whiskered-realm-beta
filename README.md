# 🐾 Ninja Cat: The Whiskered Realm

![Game Status](https://img.shields.io/badge/Platform-HTML5%20%7C%20Web-blue)
![Genre](https://img.shields.io/badge/Genre-2D%20Action%20RPG%20%2F%20Platformer-orange)
![Controls](https://img.shields.io/badge/Controls-PC%20%26%20Mobile%20Touch-green)

**Ninja Cat: The Whiskered Realm** is a fast-paced, 2D side-scrolling Action RPG & Platformer built entirely in vanilla HTML5 Canvas, CSS3, and JavaScript. Step into the paws of a Siamese Ninja Cat with 9 lives, battle quirky enemies across 8 whimsical kingdoms, defeat menacing bosses, catch salmon in the Aquarium Bonus Stage, and upgrade your gear at the Cat Bazaar!

---

## ✨ Key Features

* **8 Unique Kingdoms & Boss Battles:** Journey through 8 distinct themed stages—from *Cozy Cat Village* to the *Great Catnap Citadel*—each featuring parallax scrolling backgrounds, 2 unique minion types, and a multi-phase boss fight.
* **Fast-Paced Combat & Skill System:** Unleash 5 unlockable skills (*Strike, Slam, Shuriken, Shockwave, and Ultimate Tempest*) with visual radar cooldowns, Hit Stop impact frames, and dynamic damage popups.
* **9 Lives & Progression System:** Manage your 9 Pink Paw lives, level up via EXP to boost your stats, and collect Whisker Coins.
* **Aquarium Bonus Stage:** After defeating a stage boss, dive into a 30-second underwater mini-game to collect falling salmon steaks and rare golden fish for bonus rewards.
* **Cat Bazaar (Upgrade Shop):** Spend hard-earned Whisker Coins between stages to restore lives, upgrade Attack, Max HP, and Speed, or unlock new skills permanently.
* **Procedural Web Audio BGM & SFX:** Dynamic, original synthesizer background music and skill sound effects generated in real-time via the Web Audio API—no external audio files required.
* **Cross-Platform Controls:** Seamless support for both Desktop (Keyboard) and Mobile devices (Responsive Touch D-Pad, Gestures, and Radial Cat Paw Skill Menu).
* **Auto-Save System:** Automatically saves your stage progress, level, coins, upgrades, and unlocked skills locally via `localStorage`.

---

## 🗺️ Stages & Bosses

| Stage | Kingdom Name | Stage Boss |
| :--- | :--- | :--- |
| **1** | Cozy Cat Village | King Cushion |
| **2** | Fish Market Harbor | Kraken Tuna |
| **3** | Yarn Forest | Yarn Golem |
| **4** | Cardboard Castle | Box Emperor |
| **5** | Moonlit Rooftops | Nightwing Owl |
| **6** | Toy Factory | Clockwork Mecha-Mouse |
| **7** | Cloud Cat Kingdom | Cloud Griffin |
| **8** | Great Catnap Citadel | Shadow Lord |

---

## 🎮 Controls

### 💻 Desktop (PC)
| Action | Key |
| :--- | :--- |
| **Move Left / Right** | `Left Arrow` / `Right Arrow` (or `A` / `D`) |
| **Jump** | `Spacebar` / `Up Arrow` (or `W`) |
| **Dash** | Double-tap `Left` or `Right` |
| **Skills (Slots 1–5)** | `Z`, `X`, `C`, `V`, `B` |
| **Pause Game** | `P` or `ESC` |

### 📱 Mobile (Touch)
* **Movement:** On-screen directional controls / Hold Left or Right side of the screen.
* **Jump & Dash:** Swipe Up to jump; Swipe Left/Right to dash.
* **Skills:** Tap the radial Cat Paw skill buttons in the bottom-right corner (or toggle **Auto-Skill** mode).

---

## 🚀 Getting Started

### Prerequisites
Because the game loads local image assets (`.png`) onto an HTML5 Canvas and uses `localStorage`, running it via a local web server is recommended to avoid browser CORS restrictions.

### Installation & Local Play
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/your-username/ninja-cat-whiskered-realm.git](https://github.com/your-username/ninja-cat-whiskered-realm.git)
   cd ninja-cat-whiskered-realm

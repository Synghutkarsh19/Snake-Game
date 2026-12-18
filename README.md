# Snake Game (Java Swing)

A classic desktop **Snake** arcade game built in **Java** using **Swing** and **AWT**. Guide the snake across a `600×600` grid, eat apples to grow longer and increase your score, and avoid colliding with the walls or yourself.

---

## Features

- **Classic Grid Gameplay:** `600×600` px arena divided into `25×25` px cells (`24×24` grid) running on a `75 ms` `javax.swing.Timer` game loop.
- **Smooth Controls:** Arrow-key navigation (`↑`, `↓`, `←`, `→`) with 180-degree self-reversal protection.
- **Live Score & Colorful Snake:** Starts with 3 segments, tracks apples eaten in real time, and renders a green head with dynamically colored body segments.
- **Collision Detection & Game Over Screen:** Detects wall and self-collisions and displays the final score alongside a **Game Over** screen.

---

## Controls

| Key | Action |
|---|---|
| `↑` Up Arrow | Move Up |
| `↓` Down Arrow | Move Down |
| `←` Left Arrow | Move Left |
| `→` Right Arrow | Move Right |

---

## Project Structure

```text
Snake-Game/
├── Snake.iml
├── src/
│   └── com/
│       └── company/
│           ├── Main.java         # Application entry point
│           ├── GameFrame.java    # JFrame window setup (non-resizable, centered)
│           └── GamePanel.java    # Game loop, rendering, input, and collision logic
└── out/                          # Compiled output classes
```

---

## Getting Started

### Prerequisites
- **Java JDK 14+** (uses Java switch expressions in `GamePanel.java`)

### Option 1 — Run via Terminal
```bash
git clone https://github.com/Synghutkarsh19/Snake-Game.git
cd Snake-Game
javac -d out/production/Snake src/com/company/*.java
java -cp out/production/Snake com.company.Main
```

### Option 2 — Run in IntelliJ IDEA
1. Clone the repository and open the folder in **IntelliJ IDEA** (`Snake.iml`).
2. Ensure Project SDK is set to **JDK 14 or newer**.
3. Run `src/com/company/Main.java`.

# 🐍 Snake Game

A classic Snake game built with Python using the `curses` library for terminal-based gameplay.

---

## 📋 Table of Contents

- [About](#about)
- [Demo](#demo)
- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [How to Play](#how-to-play)
- [Project Structure](#project-structure)
- [Author](#author)

---

## About

This is a terminal-based Snake game written in Python. The player controls a snake that grows longer each time it eats food. The game ends when the snake collides with the walls or itself.

---

## Features

- Classic Snake gameplay in the terminal
- Real-time keyboard input handling
- Randomly spawning food after each pickup
- Collision detection (walls & self)
- Clean terminal rendering using Python's built-in `curses` library

---

## Requirements

- Python 3.x
- `curses` module *(built-in on Linux/macOS — Windows users may need `windows-curses`)*

---

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Shady98Taha/snake-game.git
cd snake-game
```

### 2. (Windows Only) Install `windows-curses`

```bash
pip install windows-curses
```

### 3. Run the Game

```bash
python snake.py
```

---

## How to Play

| Key | Action |
|-----|--------|
| ⬆️ Arrow Up | Move Up |
| ⬇️ Arrow Down | Move Down |
| ⬅️ Arrow Left | Move Left |
| ➡️ Arrow Right | Move Right |

- Eat the food (`π`) to grow your snake
- Avoid hitting the walls or your own body
- The game ends on collision — close the terminal or restart to play again

---

## Project Structure

```
Snake/
│
├── snake.py        # Main game file
└── README.md       # Project documentation
```

---

## Upload to GitHub (First Time Setup)

If you haven't pushed this project yet, run these commands from your project folder:

```bash
cd /media/shady/D/Project/Snake

git init
git add .
git commit -m "Initial commit: Snake game in Python"
git branch -M main
git remote add origin https://github.com/Shady98Taha/snake-game.git
git push -u origin main
```

---

## Author

**Shady98Taha**

- GitHub: [@Shady98Taha](https://github.com/Shady98Taha)
- Email: [shady_98taha@yahoo.com](mailto:shady_98taha@yahoo.com)

---

> *Built with Python 🐍 and the curses library*

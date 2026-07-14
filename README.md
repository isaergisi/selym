# SELYM ZIP MAN

> A compact 2D Pygame platformer prototype focused on movement, collision, collectibles and survival.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Pygame](https://img.shields.io/badge/Pygame-2.1%2B-2E8B57)

SELYM ZIP MAN is a desktop game built with Python and Pygame. Control the character, collect items, avoid the moving hazard and try to keep all three lives.

## Features

- Animated player character with left/right movement and double jump
- Sprite-mask collision detection
- Collectible score system
- Three-life system and visual damage feedback
- Restart flow after game over
- Pixel-art game assets and screenshots

## Controls

| Key | Action |
| --- | --- |
| `A` / `←` | Move left |
| `D` / `→` | Move right |
| `Space` | Jump / double jump |
| `R` | Restart after game over |

## Run locally

### Requirements

- Python 3.10 or newer
- Pygame

### Installation

```bash
git clone https://github.com/isaergisi/selym.git
cd selym
python -m pip install pygame
python main.py
```

## Project structure

```text
assets/       Game sprites, backgrounds and UI resources
images/       Gameplay screenshots used in this README
main.py       Game loop and gameplay implementation
player.py     Player-related prototype module
utils.py      Sprite and block loading helpers
```

## Screenshots

| Start screen | Gameplay | Game over |
| --- | --- | --- |
| ![Start screen](images/1.jpg) | ![Gameplay](images/2.jpg) | ![Game over](images/3.jpg) |

## Assets and attribution

This project includes third-party visual assets. Asset credits are retained for [OpenGameArt](https://opengameart.org/) and [Kenney](https://kenney.nl/assets). Their original licence terms apply to the corresponding assets.

## Author

Created by [İsa Ergişi](https://github.com/isaergisi).

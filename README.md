<div align="center">

# cub3D

### A Star Wars-Themed Raycasting Engine

*Inspired by Wolfenstein 3D — built from scratch in C with MiniLibX*

[![42](https://img.shields.io/badge/School-42-black?style=flat-square&logo=42)](https://42.fr)
[![Language](https://img.shields.io/badge/Language-C-blue?style=flat-square)](https://en.wikipedia.org/wiki/C_(programming_language))

---

<img src="screenshots/cub3D_lighsaber.png" alt="Lightsaber deployed in Death Star corridor" width="80%"/>

<br/>

<img src="screenshots/cub3D.png" alt="Exploring the Death Star with doors" width="80%"/>

</div>

---

## Overview

**cub3D** is a 42 school project that implements a real-time 3D rendering engine using the **raycasting** technique — the same approach used by *Wolfenstein 3D* (1992), one of the first FPS games ever made.

This implementation features a **Star Wars theme**, placing the player inside a Death Star environment with textured walls, animated lightsaber combat, interactive doors, a live minimap, and mouse-driven camera control.

Built entirely in **C** using the **MiniLibX** graphics library.

---

## Features

### Core Engine
- **DDA Raycasting** — efficient grid-traversal algorithm for wall detection
- **Textured Walls** — four directional textures (N/S/E/W) with perspective-correct mapping
- **Floor & Ceiling Rendering** — full texture projection or solid RGB colors
- **Collision Detection** — axis-separated movement with wall sliding
- **Frame-Time Scaling** — consistent movement speed regardless of FPS

### Bonus Features
| Feature | Description |
|---|---|
| **Minimap** | Real-time overhead view with player position, walls, and doors |
| **Doors** | Proximity-triggered animated doors with collision handling |
| **Mouse Look** | Smooth horizontal camera rotation via mouse movement |
| **Lightsaber** | Animated weapon with 6-frame deploy and 6-frame attack sequences |
| **Mouse Combat** | Left-click to attack, right-click to deploy/holster |
| **Textured Floors/Ceilings** | Perspective-correct floor and ceiling texture mapping |

---

## Controls

| Input | Action |
|:---:|---|
| `W` `A` `S` `D` | Move forward / left / backward / right |
| `← →` | Rotate camera |
| `Mouse` | Look around (horizontal) |
| `Left Click` | Attack |
| `Right Click` | Deploy / holster lightsaber |
| `ESC` | Quit |

---

## Getting Started

### Requirements

- **Linux** (X11)
- **GCC**
- **Make**
- X11 development libraries (`libXext`, `libX11`)

### Build & Run

```bash
# Clone the repository
git clone https://github.com/<your-username>/cub3D.git
cd cub3D

git clone https://github.com/42paris/minilibx-linux.git mlx

# Compile
make

# Run with the Star Wars map
./cub3d maps/starWars.cub
```

### Other Make Targets

```bash
make clean    # Remove object files
make fclean   # Remove object files and executable
make re       # Full rebuild
```

---

## Map Format

Maps use the `.cub` format — a plain text file defining textures, colors, and the level layout.

```
NO textures/north.xpm
SO textures/south.xpm
WE textures/west.xpm
EA textures/east.xpm
D  textures/door.xpm

F 220,100,0
C 225,30,0

        1111111111111111111111111
        1000000000110000000000001
        1011000001110000000000001
        100100000000000000000D001
1111111101100000111101110111111
100000000110000001110N000000001
1111111111111111111111111111111
```

| Symbol | Meaning |
|:---:|---|
| `1` | Wall |
| `0` | Empty space |
| `D` | Door |
| `N` `S` `E` `W` | Player spawn + facing direction |

---

## Architecture

```
cub3D/
├── src/                 # Source files (35+ modules)
│   ├── main.c           # Entry point
│   ├── parser.c         # .cub file parser
│   ├── rays.c           # Raycasting core
│   ├── dda.c            # DDA algorithm
│   ├── draw.c           # Rendering pipeline
│   ├── draw_fc.c        # Floor/ceiling renderer
│   ├── minimap.c        # Minimap overlay
│   ├── doors.c          # Door system
│   ├── move.c           # Player movement + collision
│   ├── handle_mouse.c   # Mouse look
│   └── ...              # Textures, HUD, utils, validation
├── inc/                 # Headers + libft
├── mlx/                 # MiniLibX library
├── textures/            # Wall/floor/ceiling/door textures (.xpm)
├── assets/              # Lightsaber sprite frames (.xpm)
├── maps/                # Level files (.cub)
└── Makefile
```

### Technical Highlights

- **Raycasting**: For each screen column, a ray is cast from the player position. The DDA algorithm steps through the grid to find wall intersections. Perpendicular distance is used to avoid fish-eye distortion, and wall height is calculated inversely proportional to distance.

- **Door System**: Doors track open percentage (0.0–1.0) and animate smoothly based on frame time. The DDA handles door plane intersections separately from walls, and collision detection prevents clipping through partially-open doors.

- **Weapon Animation**: A state machine manages four weapon states (holstered → deploying → attacking → retracting). Timer-driven frame advancement ensures consistent animation speed across varying frame rates.

---





<div align="center">

*Developed by [Mykyta Ivanov](https://github.com/myivanov-c) *

</div>

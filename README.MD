<p align="center">
  <img src="Useful Information/FunkyFish.png" width="260">
  <img src="Useful Information/Kangaroo.png" width="260">
  <img src="Useful Information/Markham.png" width="260">
  <img src="Useful Information/BanBam.png" width="260">
  <img src="Useful Information/StrengthAndSkill.png" width="260">
  <img src="Useful Information/Ikki.png" width="260">
</p>

<h1 align="center">Kangaroo FPGA Core</h1>

<p align="center">
  Arcade hardware implementation for MiSTer FPGA
</p>

---

## Overview

FPGA implementation of **Kangaroo (1982)** and the other Sun Electronics games on two arcade boards: the Kangaroo
board (Kangaroo, Funky Fish) and the Markham board (Markham, Strength & Skill, BanBam, Ikki and their versions).
One core runs them all; the `.mra` you launch selects the game and its board.

This core targets MiSTer FPGA and aims for accurate gameplay behavior, video timing, and sound reproduction.

---

## Core Information

| Field        | Value |
|--------------|--------|
| Core Name    | Kangaroo |
| Developer    | Sun Electronics (and licensees) |
| Players      | 1–2 alternating |

## Games

6 games, plus 6 other versions in `_alternatives`:

| Game | Year | Genre | MAME set | Other versions (`_alternatives`) |
|------|------|-------|----------|----------------------------------|
| Funky Fish | 1981 | Platform | `fnkyfish` | – |
| Kangaroo | 1982 | Platform | `kangaroo` | Kangaroo (Atari), Kangaroo (Bootleg), Kangaroo (Löwen-Automaten) |
| Markham | 1983 | Shooter | `markham` | – |
| BanBam | 1984 | Maze | `banbam` | Pettan Pyuu (Japan) |
| Strength & Skill | 1984 | Sports | `strnskil` | The Guiness (Japan) |
| Ikki | 1985 | Action | `ikki` | Farmers Rebellion |

---

## Controls

Default MiSTer gamepad mapping:

| Games | D-Pad / Joystick | A | B | Select | Start | Right Shoulder | Left Shoulder |
|-------|------------------|---|---|--------|-------|----------------|---------------|
| Funky Fish | Move (8-way) | – | Bubbles / Tongue | Coin | Start 1P | Start 2P | Pause |
| Kangaroo | Move (8-way) | Jump | Punch | Coin | Start 1P | Start 2P | Pause |
| Markham, Strength & Skill | Move (8-way) | Fire | Button 2 | Coin | Start 1P | Start 2P | Pause |
| BanBam | Move (4-way) | Fire | – | Coin | Start 1P | Start 2P | Pause |
| Ikki | Move (8-way) | Fire | – | Coin | Start 1P | Start 2P | Pause |

---

## Features

- Arcade-accurate CPU timing
- Sprite priority and layer handling
- High score saving support on every game
- Flip Screen option: the whole picture turned 180° in the core (HDMI and analog)
- Two arcade boards in one core (Kangaroo, Markham)
- MiSTer-compatible .mra provided
- Verified ROM definitions with checksums

---

## ROM Requirements

ROM files are **not included**.

To use this arcade core, you must provide legally obtained ROM files.

To simplify setup:

- `.mra` files are provided in the **Releases** section.
- The `.mra` specifies all required ROM files along with checksums.
- The ROM `.zip` filename corresponds to the naming convention used by the MAME project.

For setup instructions and environment configuration, refer to:

MiSTer Arcade ROM guide:  
https://github.com/MiSTer-devel/Main_MiSTer/wiki/Arcade-Roms

---

## Installation

1. Copy the core `.rbf` file to your MiSTer `/_Arcade/cores` folder.
2. Copy the `.mra` files to your MiSTer `/_Arcade` folder (the `_alternatives` folder holds the other versions).
3. Place the appropriate ROM `.zip` files in your `/games/mame` directory.
4. Launch the core from the MiSTer Arcade menu.

---

## Legal Notice

This project contains **no copyrighted game data**.

Users are responsible for obtaining and using ROM files in accordance with applicable laws.

Do not request ROM files in issues or discussions.

---

## Credits

FPGA core development: RodimusFVC 
Original arcade game © Sun Electronics

---

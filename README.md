# 2D Platformer (Godot)

> A small pixel-art platformer built in Godot 4 with GDScript.

A starter platformer with a controllable knight, platforms and collectable coins. The assets folder also holds slime, fruit, music and sound files for extending the level.

## Features

- Character movement with gravity and jumping (`CharacterBody2D`)
- Coins that are collected on contact
- Reusable scenes for the player, coins and platforms
- Pixel-perfect rendering with nearest-neighbour texture filtering

## Controls

| Action | Input |
| --- | --- |
| Move | Left / right arrow keys |
| Jump | Space or Enter |

## Files

- `project.godot` - project settings
- `scenes/game.tscn` - main level
- `scenes/player.tscn`, `scenes/coin.tscn`, `scenes/platform.tscn` - reusable objects
- `scripts/player.gd` - movement and jumping
- `scripts/coin.gd` - coin pickup
- `assets/` - fonts, music, sounds and sprites
- `Godot.docx` - project document

## Getting started

```bash
git clone https://github.com/DURKESH-KUMAR/2D-Platformer-Godot.git
cd 2D-Platformer-Godot
```

1. Install Godot 4.7 or later.
2. In the Project Manager choose **Import** and select `project.godot`.
3. Press **F5** to play.

## Author

**Durkesh Kumar S** - [GitHub](https://github.com/DURKESH-KUMAR) | [LinkedIn](https://www.linkedin.com/in/durkeshkumar)

# The Last Roadster

A 2D physics driving game made in Godot 4. Earth is dying: drive the last Roadster through ten chapters to a wormhole, then on to the Moon, Mars and Adrian.

## Play in your browser

**https://sakshi-911.github.io/roadster-beyond-earth/**

Nothing to install. About 100 MB, so the first load takes a moment. Works best in Chrome on a computer.

## Run it on your computer

Works on Windows, macOS and Linux.

1. Install [Godot 4.7](https://godotengine.org/download) (the standard version).
2. Get the code:
   ```
   git clone https://github.com/sakshi-911/roadster-v1.git
   ```
   No git? Use **Code → Download ZIP** on this page and unzip it.
3. Open Godot, click **Import**, and pick `project.godot` in the `roadster-v1` folder.
4. Wait for the first import to finish, then press **F5** (**Cmd+B** on a Mac).

## Controls

| Key | Does |
|---|---|
| → / ← | Drive / brake and reverse |
| ↑ | Both thrusters (fly) |
| Z / X | Tail / nose thruster (tip the car) |
| ↓ | Suction fans (stick to steep or upside-down road) |
| M | Story messages |

Phones and tablets get on-screen buttons.

## Project structure

```
roadster-v1/
├── car/        the car: body, wheels, thrusters, fans, canopy, spoiler
├── track/      the endless road and everything on it
├── world/      game scene, worlds, sky, camera
├── ui/         menu, HUD, title cards, touch buttons
├── systems/    settings, progress, sound
├── assets/     pictures, audio, fonts
├── docs/       guides, plan, story
└── tools/      scripts that prepare art and sound
```

The game starts at `ui/menu.tscn`; driving happens in `world/node_2d.tscn`.

More detail: [how the code works](docs/STRUCTURE.md) and [how the car's physics works](docs/PHYSICS.md).

---
A fan project, not affiliated with Tesla or SpaceX.

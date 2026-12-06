# Hollowwatch · The Bell Below

[อ่านภาษาไทย](README.md)

**A single-player, top-down 2D dark fantasy game prototype.** You manage a frontier village and send adventurers to explore what lies beneath a ruined bell tower. Workers and supplies determine how well prepared your party is. What it brings home opens paths to better equipment and village upgrades.

![Hollowwatch village in game, with buildings along a dirt road, a river crossing, and the right-hand shortcut panel](screenshots/01-village.png)

## What you do

| Part of the game | A decision you make |
| --- | --- |
| Run the village | Divide workers among wood, food, stone, and water production. Check housing and available workers before expanding. |
| Shape the settlement | Clear removable trees or rocks, place or move buildings, and extend roads or bridges where the terrain permits. |
| Prepare an expedition | Form a party from the Warden, Ranger, and Arcanist, choose equipment, and reserve food for the trip. |
| Explore dungeons | Bring an Iron Seal home from Cinder Cellar, upgrade the Watch Hall, and open the route to Bellroot Crypt. |
| Plan across the region | Explore Bellwater Reach, found additional settlements, and trade or negotiate with independent towns. |

**Auto** lets the party handle attacks and skills, **Orders** lets you focus a target and trigger skills, and **Direct** lets you move and attack with the selected hero. Switching modes lets you watch the whole party or take control of a particular moment.

## Interface and controls

Click a building for its own management options. Hover to check its status and worker count. The right-hand shortcut panel folds away and changes with context. In the village and regional map, you can reassign shortcuts, adjust interface scale, and hide or restore the HUD.

| Default input | Action |
| --- | --- |
| **B / V / M** | Build / Village Overview / World Map |
| **R / G / J / I** | Roster / Party / Expeditions / Inventory |
| **Hold Left Alt** | Show names of visible buildings |
| **F10 / F11 / Esc** | Settings / hide or show HUD / close or cancel |
| **Right drag / mouse wheel / Home** | Pan / zoom / recenter |

## Tools and roles

Hollowwatch uses **Godot 4.7.2** and **GDScript**. **PixelFX** was used to create and export pixel effects, and **Godot MCP Toolkit** was used to launch scenes, send inputs, inspect outcomes, and capture gameplay. Some art was generated procedurally. **ImageGen** helped create material for selected character sets that were then prepared for in-game animation.

The project developer defined the concept, scope, priorities, and acceptance criteria, set the art direction, and used test results to decide what to refine. AI assisted with architecture, implementation and debugging, selected art work, and testing in Godot. See the [AI-assisted workflow](docs/AI_WORKFLOW.md) for examples.

## Prototype screenshots

| Village management | Combat |
| --- | --- |
| [![Village Overview showing population, workers, and buildings](screenshots/03-population.png)](screenshots/03-population.png) | [![Orders mode in Cinder Cellar with the party command panel](screenshots/06-combat-orders.png)](screenshots/06-combat-orders.png) |

[Construction](screenshots/02-construction.png) · [Expedition selection](screenshots/04-expeditions.png) · [Inside Cinder Cellar](screenshots/05-cinder-cellar.png) · [Settings](screenshots/07-interface.png) · [Regional map](screenshots/08-world-map.png) · [Godot Editor](screenshots/09-godot-editor.png)

## Status and documentation

Hollowwatch is a **prototype in development and testing**. The settlement and dungeon loop is playable in the main scene. First-time player research and GPU profiling remain open. This portfolio contains project documentation and development screenshots.

- [Game Design](docs/GAME_DESIGN.md) · Concept, player loop, and design decisions
- [Game Systems](docs/GAME_SYSTEMS.md) · Implemented systems and how they fit together
- [Development Status](docs/DEVELOPMENT_STATUS.md) · Milestones, status, and test evidence
- [AI-Assisted Workflow](docs/AI_WORKFLOW.md) · Responsibilities and development examples
- [Roadmap](docs/ROADMAP.md) · Open items and criteria for future work

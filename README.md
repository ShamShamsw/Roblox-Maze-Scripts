# Roblox Maze Scripts

A collection of Roblox Luau scripts and design notes for maze gameplay, including enemy NPCs, pressure-plate puzzles, and spike traps.

## What's in this repository?

- **`Scripts/`** — Scripts for enemy management and pathfinding, pressure plates, and traps.
- **`Notes/`** — Design requirements, setup considerations, and behavior notes for maze mechanics.

## Scripts

| Script or folder | Intended use |
| --- | --- |
| `Scripts/EnemyAreaConfig` | Configure enemy limits and spawn areas |
| `Scripts/EnemyManager` and `Scripts/EnemyManagerRunner` | Manage enemy counts across maze areas |
| `Scripts/EnemyPathfinding` | Enemy NPC movement and pathfinding |
| `Scripts/EnemyKillCube` | Eliminate enemies and coordinate replacement checks |
| `Scripts/Enemy-Spawning Pressure Plate` | Spawn an enemy when a pressure plate is activated |
| `Scripts/PushBlockOffPlate` | Trigger a mechanism when a block is pushed off a plate |
| `Scripts/SpikeWall` | Moving spike-wall trap |
| `Scripts/CeilingTrap` | Falling ceiling trap |

Check each script and its related note for required Roblox objects, names, and configuration before using it. The script list describes intended roles; it does not guarantee every script is complete or ready to drop into a game.

## Design notes

- [Maze layout and object structure](Notes/Layout)
- [Enemy setup](Notes/NPC%20Enemy.md)
- [NPC movement and pathfinding](Notes/NPC%20Movement.md)
- [Enemy limits per area](Notes/Enemy%20Maximum%20and%20Minimum%20Per%20Area.md)
- [Pressure plate](Notes/Pressure%20Plate.md)
- [Enemy-spawning pressure plate](Notes/Enemy%20Pressure%20Plate.md)
- [Green pressure plate](Notes/Green%20Pressure%20Plate.md)
- [Spike wall](Notes/Spike%20Wall.md)
- [Ceiling spike trap](Notes/Spike%20Trap%20Ceiling)

## These Scripts are meant as guides.

1. Review the note for the mechanic you want to use.
2. Inspect the corresponding script and confirm its required objects, names, and script type.
3. Set up those objects in Roblox Studio and adjust the script for your place.
4. Test the mechanic in Studio, including edge cases such as multiple players, missing objects, and enemies being removed unexpectedly.

These scripts are intended for server-controlled gameplay where appropriate. Validate detection, spawning, movement, and damage on the server rather than relying on client-triggered events.

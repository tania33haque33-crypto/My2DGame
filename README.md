# Blue Boy Adventure

A 2D tile-based adventure game built with Java and Swing.

## Prerequisites

- Java JDK 8 or higher
- Eclipse IDE (recommended, project files included)

## Project Structure

```
My2DGame/
├── src/
│   ├── ai/            # Pathfinding
│   ├── data/          # Save/Load
│   ├── entity/        # Player and entity classes
│   ├── environment/   # Environment management
│   ├── main/          # Core game loop, UI, input, collision
│   ├── monster/       # Monster AI and behavior
│   ├── object/        # Game objects (items, props)
│   ├── tile/          # Tile and map rendering
│   └── tile_interactive/ # Interactive tiles
├── res/
│   ├── font/          # Game fonts
│   ├── maps/          # Map data files
│   ├── monster/       # Monster sprites
│   ├── npc/           # NPC sprites
│   ├── objects/       # Object sprites
│   ├── player/        # Player sprites
│   ├── projectile/    # Projectile sprites
│   ├── sound/         # Sound effects
│   ├── tiles/         # Tile textures
│   └── tiles_interactive/ # Interactive tile textures
├── config.txt         # Game configuration
├── save.dat           # Save file
└── .project           # Eclipse project file
```

## How to Run

### Using Eclipse
1. Open Eclipse and select `File > Import > General > Existing Projects into Workspace`
2. Browse to the project root and finish importing
3. Run `src/main/Main.java`

### Using Command Line
```bash
javac -d bin src/**/*.java
java -cp bin main.Main
```

## Controls

- **W/A/S/D** or **Arrow Keys** - Move
- **Enter** - Interact / Confirm
- **Space** - Shoot / Action
- **P** - Pause
- **M** - Minimap
- **F** - Fullscreen
- **Esc** - Open menu

## Features

- Tile-based 2D world with multiple maps
- Day/night cycle and dynamic lighting
- Player movement and collision detection
- NPC interaction and dialogue
- Monster AI with pathfinding
- Inventory and item management
- Save/Load system
- Sound effects and background music
- Destructible interactive tiles

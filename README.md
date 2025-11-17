# Tube Runner 3D

A polished first-person 3D endless runner game built in Java. Navigate through a cylindrical tube, avoid obstacles, and survive as long as possible as your speed increases!

## Features

- **True 3D Rendering**: Custom perspective projection engine for authentic 3D graphics
- **Automatic Forward Movement**: Player moves forward automatically down the tube
- **Obstacle Avoidance**: Dodge colorful cube obstacles that spawn ahead
- **Chaser Enemies**: Red obstacles that actively chase the player
- **Fuel System**: Fly upward using spacebar, but fuel is limited and recharges over time
- **Gravity Physics**: Realistic gravity pulls the player downward
- **Increasing Difficulty**: Speed gradually increases over time
- **Level Progression**: Complete levels by reaching the finish line
- **Tube Environment**: Navigate through a cylindrical 3D tube
- **Collision Detection**: Precise collision detection with obstacles
- **Polished UI**: Clean interface with score tracking, speed, timer, fuel bar, and level progress
- **High Score System**: Persistent high scores saved to JSON file

## Controls

### Movement

- **A** or **←** - Move left
- **D** or **→** - Move right
- **SPACE** - Fly upward (consumes fuel)

### Game Controls

- **ENTER** - Start game (from menu) / Restart (from game over)
- **R** - Restart game

## Gameplay

1. **Start**: Press ENTER from the menu to begin
2. **Automatic Movement**: You automatically move forward through the tube - no need to press forward!
3. **Dodge**: Use A/D or arrow keys to move left/right to avoid obstacles
4. **Fly**: Press SPACE to fly upward, but watch your fuel gauge
5. **Gravity**: You'll fall naturally due to gravity - use flying to stay airborne
6. **Score**: Gain 10 points for each obstacle you successfully pass
7. **Speed**: Your speed increases over time, making the game progressively harder
8. **Levels**: Reach the green finish line to complete a level and advance
9. **Survive**: Try to survive as long as possible and achieve the highest score!

## How to Run

### Quick Start

```bash
chmod +x compile_and_run.sh
./compile_and_run.sh
```

### Manual Compilation

```bash
# Create bin directory
mkdir -p bin

# Compile
javac -d bin *.java

# Run
cd bin
java com.mygame.cubecollector.Game
```

## Project Structure

```
3d/
├── Game.java          - Main game loop and window management
├── GameState.java     - Game state management and obstacle spawning
├── GamePanel.java     - Double-buffered rendering panel
├── Camera.java        - 3D camera with automatic forward movement
├── Vector3D.java      - 3D vector math utilities
├── Obstacle.java      - 3D obstacle entities
├── ChaserObstacle.java - Obstacles that chase the player
├── Renderer3D.java    - 3D rendering system with tube and obstacles
├── InputManager.java  - Keyboard input handling
├── HighScoreManager.java - High score persistence
├── compile_and_run.sh - Build and run script
└── README.md          - This file
```

## How the Project Works

### Architecture Overview

The game follows a modular architecture with clear separation of concerns:

1. **Game Loop**: The `Game` class implements `Runnable` and runs a game loop at 60 FPS, updating game state and rendering each frame
2. **State Management**: `GameState` manages all game entities (obstacles, chasers, camera) and game logic
3. **Rendering**: `Renderer3D` handles all 3D-to-2D projection and drawing
4. **Input**: `InputManager` processes keyboard input and updates game state accordingly
5. **Physics**: `Camera` handles player movement, gravity, fuel consumption, and automatic forward motion

### Game Loop

The game uses a frame-rate independent game loop:

```java
while (running) {
    double deltaTime = (now - lastTime) / 1_000_000_000.0; // Convert nanoseconds to seconds
    update(deltaTime);  // Update game state
    render();           // Render frame
}
```

This ensures smooth gameplay regardless of frame rate variations.

## How Shapes Are Made

### 3D Cube Generation

Cubes are created using **8 vertices** and **12 edges**:

1. **Vertex Generation**: Each cube has 8 corner vertices defined relative to its center:

   ```java
   // 8 corners of a cube (half-size offset from center)
   Vector3D[] corners = {
       new Vector3D(-half, -half, -half),  // Bottom-left-back
       new Vector3D(half, -half, -half),   // Bottom-right-back
       // ... 6 more vertices
   };
   ```

2. **Edge Definition**: 12 edges connect the vertices:

   - 4 edges for front face
   - 4 edges for back face
   - 4 edges connecting front to back

3. **Wireframe Rendering**: Only edges are drawn, creating a wireframe cube effect

### Tube Generation

The cylindrical tube is created using **rings** and **connecting lines**:

1. **Rings**: Circles drawn in the X-Z plane at different Y positions (forward/backward)

   ```java
   // Generate circle points
   for (int i = 0; i <= segments; i++) {
       double angle = (i * 2.0 * Math.PI) / segments;
       double x = tubeRadius * Math.cos(angle);
       double z = tubeRadius * Math.sin(angle);
       // Position at Y coordinate (forward position)
   }
   ```

2. **Connecting Lines**: Vertical lines connect corresponding points on adjacent rings, creating the tube structure

3. **Dynamic Spawning**: Rings are continuously spawned ahead of the player and removed when behind

### 3D to 2D Projection

All 3D shapes are projected to 2D screen coordinates using **perspective projection**:

```java
// Perspective projection formula
double fov = 75.0; // Field of view
double f = 1.0 / Math.tan(Math.toRadians(fov / 2));
double x3d = relative.x / relative.y * f;  // X maps to screen X
double z3d = relative.z / relative.y * f;  // Z maps to screen Y
// Y is depth (forward/backward)
```

This creates realistic depth perception where distant objects appear smaller.

## How the Game Works

### Coordinate System

The game uses a custom 3D coordinate system:

- **X-axis**: Left/Right (horizontal)
- **Y-axis**: Forward/Backward (depth, player moves in +Y direction)
- **Z-axis**: Up/Down (vertical)

### Automatic Forward Movement

The player automatically moves forward through the tube:

- Forward speed starts at 12 units/second
- Speed increases by 1.0 unit/second every second
- This creates increasing difficulty over time

### Obstacle System

1. **Spawn System**:

   - Regular obstacles spawn every 0.7 seconds
   - Chaser obstacles spawn every 1.3 seconds
   - Obstacles spawn ahead of the player at Y + 25 units

2. **Movement**:

   - Obstacles move backward (negative Y) at the player's forward speed
   - This creates the illusion that the player is moving forward
   - Chasers also move toward the player's X,Z position

3. **Collision Detection**:
   ```java
   double distance = position.distance(playerPos);
   return distance < (size / 2.0 + playerRadius);
   ```
   Uses sphere-sphere collision detection

### Physics System

1. **Gravity**: Constant downward force (30 units/s²) pulls player down
2. **Flying**: Pressing SPACE applies upward force (50 units/s²) but consumes fuel
3. **Fuel System**:
   - Maximum fuel: 100 units
   - Consumption: 30 units/second while flying
   - Recharge: 20 units/second when not flying
4. **Ground Collision**: Player cannot fall below Z = -2.0 (ground level)

### Level System

- Each level is 500 units long
- Level length increases with each level (500 × level number)
- Green finish line appears when approaching level end
- Completing a level starts the next level with cleared obstacles

### Scoring System

- **+10 points** for each obstacle passed
- Score persists across levels
- High scores saved to `highscore.json`

## Java Features Used

### Core Java Features

1. **Object-Oriented Programming**:

   - Classes and objects for game entities
   - Inheritance (`ChaserObstacle extends Obstacle`)
   - Encapsulation (private fields with public getters)
   - Polymorphism (overridden methods)

2. **Interfaces**:

   - `Runnable` interface for game loop threading
   - `KeyListener` interface for keyboard input

3. **Collections Framework**:

   - `ArrayList` for dynamic lists (obstacles, chasers, rings)
   - `List` interface for type safety
   - `Iterator` for safe iteration during removal

4. **Exception Handling**:
   - Try-catch blocks for file I/O operations
   - Graceful error handling for high score loading

### Java Swing (GUI)

1. **JFrame**: Main application window
2. **JPanel**: Custom rendering surface (`GamePanel`)
3. **Graphics2D**: 2D graphics rendering with:

   - `drawLine()` for wireframe shapes
   - `fillRect()` for UI elements
   - `drawString()` for text rendering
   - Color and stroke customization

4. **Double Buffering**:
   - `BufferedImage` for off-screen rendering
   - Prevents flickering during rendering

### Threading

1. **Thread Management**:

   - Game loop runs in separate thread
   - `Thread.sleep()` for FPS limiting
   - `SwingUtilities.invokeLater()` for thread-safe GUI updates

2. **Frame Rate Control**:
   - Target 60 FPS
   - Delta time calculation for frame-rate independent movement

### File I/O

1. **File Reading/Writing**:
   - `Files.readAllBytes()` and `Files.write()` for JSON persistence
   - Simple JSON parsing without external libraries
   - Error handling for missing files

### Math Operations

1. **Trigonometric Functions**:

   - `Math.sin()`, `Math.cos()`, `Math.atan2()` for circular calculations
   - Used for tube rings and rotations

2. **Vector Mathematics**:

   - Custom `Vector3D` class with:
     - Dot product, cross product
     - Distance calculations
     - Normalization
     - Rotation around Y-axis

3. **3D Transformations**:
   - Perspective projection
   - Coordinate system transformations
   - Depth-based alpha blending

### Advanced Features

1. **Enumerations**: `GameMode` enum for game states (MENU, PLAYING, GAME_OVER)
2. **Static Constants**: Class-level constants for configuration
3. **Method Overloading**: Multiple constructors and update methods
4. **Lambda Expressions**: Used in sorting obstacles by distance
5. **String Formatting**: `String.format()` for UI text

## Technical Details

### 3D Rendering Pipeline

1. **World Space**: Objects exist in 3D coordinate system
2. **Camera Space**: Transform relative to camera position
3. **Projection**: Perspective projection to 2D screen coordinates
4. **Rasterization**: Draw lines and shapes using Graphics2D

### Depth Sorting

Obstacles are sorted by distance (back to front) before rendering:

```java
sortedObstacles.sort((a, b) -> {
    double distA = camera.getPosition().distance(a.getPosition());
    double distB = camera.getPosition().distance(b.getPosition());
    return Double.compare(distB, distA); // Back to front
});
```

This ensures proper rendering order with depth-based alpha blending.

### Collision Detection

Uses **sphere-sphere collision**:

- Player: sphere with radius 0.4
- Obstacles: sphere with radius = size/2
- Collision when: `distance < (playerRadius + obstacleRadius)`

### Performance Optimizations

1. **Object Pooling**: Obstacles removed when far behind player
2. **Culling**: Only render objects within visible range
3. **Double Buffering**: Smooth rendering without flicker
4. **Delta Time Capping**: Prevents huge time jumps from lag

## Requirements

- Java JDK 8 or higher
- No external dependencies (pure Java with Swing)

## Gameplay Tips

1. **Stay Centered**: Start in the center of the tube for maximum maneuverability
2. **Manage Fuel**: Don't fly continuously - let fuel recharge when possible
3. **Plan Ahead**: Watch for obstacles coming toward you and plan your path
4. **Use Gravity**: Sometimes it's better to fall than waste fuel
5. **React Quickly**: As speed increases, obstacles come faster - stay alert!
6. **Tube Boundaries**: You can't move outside the tube walls - use them to your advantage
7. **Depth Perception**: Use the depth fading to judge how far away obstacles are
8. **Watch for Chasers**: Red obstacles actively chase you - they're more dangerous!

Enjoy running through the tube!

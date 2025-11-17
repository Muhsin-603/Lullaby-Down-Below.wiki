# 🔧 Technical Implementation

This page details the core architecture of the custom game engine.

### Core Systems
* **Game Loop**: Stable 60 FPS with delta time calculations
* **Rendering Pipeline**: Efficient Java Swing-based graphics system
* **Input Handling**: Responsive keyboard controls with state management

### Entity Framework
* **Player System**: Health management, movement states, sprite animations
* **Spider AI**: Waypoint following, rotation calculations, collision avoidance
* **Food System**: Strategic placement with validity checking

### World Management
* **Tile System**: 64x64 pixel tiles with type-based properties
* **Camera**: Player-following viewport with culling optimization
* **Collision**: Multi-layer detection (entity-to-entity, entity-to-wall)
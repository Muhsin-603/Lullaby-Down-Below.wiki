# ✨ Features (Current & Planned)

### Custom Java Game Engine
* Built from the ground up using Java Swing
* Stable 60 FPS game loop with tilemap loading from .txt files
* Dynamic camera system with viewport culling
* Advanced resource management

### Full UI & Game Loop
* Complete state machine (MAIN_MENU, PLAYING, GAME_OVER)
* Interactive menu with custom fonts and background
* Seamless game flow with proper state transitions
* Robust `reset()` mechanism for game restart

### Atmospheric Elements
* Background music for menu and gameplay
* Sound effects for key actions (selection, eating, getting webbed)
* Dynamic shadow system for stealth mechanics
* Environmental storytelling through level design

### Core Gameplay Elements
* Vulnerable protagonist (baby) with unique movement constraints
* Companion NPC system (glowing snail guide) - *Planned*
* Hunger/Cry mechanic affecting stealth - *Planned*
* Interactive environment (sticky floors, water, shadows)

### Advanced Enemy AI
* Multi-state behavior system (patrol, chase, return)
* Level-defined patrol paths
* Line-of-sight and sound detection
* Intelligent pathfinding
* Wall avoidance and obstacle navigation
* Dynamic state transitions based on player actions

### Stealth & Survival Mechanics
* Shadow-based hiding system
* Toy decoy placement - *Planned*
* Web trap avoidance
* Sound-based detection system
* Progressive difficulty scaling

### Resource Management
* Hunger system affecting crying mechanics - *Planned*
* Food collection and placement
* Strategic resource distribution
* Risk/reward exploration incentives

### Survival Systems
* Real-time health management
* Visual HUD with status effects
* Strategic food placement system
* Constant tension through health decay
* Multiple challenge levels

### Robust Physics Engine
* Circular collision detection for entity interactions
* Tile-based environmental collision system
* Precise hitbox calculations for all game entities
* Smart bounded camera following
* Optimized collision checks with spatial partitioning
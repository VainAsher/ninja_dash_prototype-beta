# Ninja Dash

> *A precision platformer where mastery of movement meets procedural mayhem*

[![Python 3.7+](https://img.shields.io/badge/python-3.7+-blue.svg)](https://www.python.org/downloads/)
[![Pygame 2.0+](https://img.shields.io/badge/pygame-2.0+-green.svg)](https://www.pygame.org/)
[![Development Status](https://img.shields.io/badge/status-beta--prototype-yellow.svg)]()
[![Progress](https://img.shields.io/badge/completion-~30%25-orange.svg)]()

---

## What is Ninja Dash?

**Ninja Dash** is an ambitious Python-based platformer that pushes the boundaries of movement mechanics in 2D games. Built from the ground up with Pygame, it combines precision platforming with a deep, modular ability system and procedurally generated levels that ensure no two runs are ever the same.

This isn't just another platformer—it's a **movement laboratory** where every mechanic is finely tuned, every ability carefully crafted, and every jump purposefully designed.

### Core Philosophy

- **Movement First**: Tight, responsive controls with frame-perfect precision
- **Depth Through Simplicity**: Simple inputs, complex possibilities
- **Mastery Rewarded**: High skill ceiling with mechanics that feel amazing when executed perfectly
- **Procedural Variety**: Unique level layouts every playthrough
- **Modular Architecture**: Clean, testable, extensible codebase built for long-term development

---

## Current Features

### Advanced Movement System

The heart of Ninja Dash is its **modular ability system**—a fully refactored, self-contained architecture where each ability manages its own state, cooldowns, and activation logic.

#### Available Abilities (8 Implemented)

**Core Movement**
- **Double Jump** - Air control with multi-jump mechanics
- **Dash** - Burst of speed with cooldown management
- **Wall Jump** - Launch off walls with directional control
- **Slide** - Crouch while moving for momentum preservation

**Advanced Techniques**
- **Shadow Step** - Phase through walls (3 charges per level)
- **Wall Cling** - Stick to walls with stamina-based duration
- **Air Dodge** - Quick aerial evasion with invulnerability frames
- **Glide** - Slow your fall with sustained air control

#### Planned Abilities (6 Remaining)
- Grappling Hook, Ground Pound, Double Dash
- Time Slow, Teleport, Stomp Jump

### Procedural Level Generation

Every level is **procedurally generated** using a sophisticated multi-stage algorithm:

- **Maze-based structure** with guaranteed solvable paths
- **Ability-aware challenges** that adapt to unlocked moves
- **Difficulty scaling** with configurable presets (Easy, Medium, Hard)
- **Seed support** for reproducible level generation
- **Entity placement** with collision avoidance and spawn rate tuning

The level generator has been **fully modularized** into a clean package structure:

```
level_gen/
├── generator.py          # Main coordination (~22K lines)
├── entity_placer.py      # Smart entity spawning (~11K)
├── maze_generator.py     # Maze/path generation
├── ability_features.py   # Ability-specific challenges
├── decorations.py        # Platforms and visual elements
├── structures.py         # Unified Room class
└── constants/            # Configuration constants
```

### Progression & Collectibles

- **Ability Orb System** - Rare collectibles (0.3% spawn rate) that unlock new abilities
- **Power-ups** - Temporary buffs (Speed Boost, Triple Jump, Coin Magnet, etc.)
- **Collectibles** - Coins, gems, keys, fragments, treasure chests
- **High Score Tracking** - Compete against your best runs
- **Persistent Unlocks** - Progress carries across playthroughs

### Controls & Customization

- **Data-driven controls** - Fully customizable keybindings via JSON
- **No hardcoded keys** - Every input configurable
- **In-game controls viewer** - Press F1 to view current bindings
- **Conflict detection** - Prevents duplicate key assignments
- **User overrides** - Persistent custom keybindings

---

## Installation

### Requirements

- Python 3.7 or higher
- Pygame 2.0.0 or higher

### Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/VainAsher/ninja_dash_prototype.git
   cd ninja_dash_prototype-beta
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the game**

   **Linux/Mac:**
   ```bash
   ./run_game.sh
   ```

   **Windows:**
   ```bash
   run_game.bat
   ```

   **Direct Python:**
   ```bash
   python main.py
   ```

---

## How to Play

1. **Navigate** procedurally generated levels using your arsenal of movement abilities
2. **Collect** coins, gems, and rare ability orbs
3. **Master** advanced techniques like wall-jumping, dashing, and shadow stepping
4. **Reach** the exit gate to complete each level
5. **Unlock** new abilities as you collect orbs
6. **Compete** for high scores and perfect runs

---

## Controls

### Default Keybindings

**Movement**
- `←/→ Arrow` - Move left/right
- `↑ Arrow / Space` - Jump
- `↓ Arrow` - Crouch / Fast fall
- `Shift` - Dash

**Advanced Abilities**
- `Q` - Shadow Step (phase through walls)
- `E` - Grapple
- `C` - Air Dodge
- `V` - Slide
- `Z` - Time Slow
- `R` - Teleport

**System**
- `Escape` - Pause menu
- `F1` - View controls

**All controls are fully customizable** through the settings menu or by editing `data/controls.json`.

---

## Project Architecture

### Code Statistics

- **93 Python modules** (~22,830 lines of code)
- **2,937 lines** of comprehensive unit tests
- **Modular package structure** for maintainability
- **Test coverage** for core systems (abilities, level generation)

### Key Systems

#### Ability System Architecture

```python
abilities/
├── __init__.py           # 6 base classes (Ability, ResourceAbility, etc.)
├── movement.py           # Core movement abilities (16K lines)
├── advanced.py           # Advanced abilities (20K lines)
├── combat.py             # Combat abilities (partial)
├── modifiers.py          # Runtime ability enhancement system
├── combos.py             # Combo detection framework
├── animation_events.py   # Animation hook system
└── performance.py        # Performance optimization utilities
```

**Base Classes:**
- `Ability` - Abstract base for all abilities
- `ResourceAbility` - Charge/stamina-based abilities
- `CooldownAbility` - Time-based cooldown abilities
- `StaminaAbility` - Continuous stamina drain abilities
- `AmmoAbility` - Ammo-based abilities
- `CombinedCostAbility` - Multiple resource costs

**Features:**
- Self-contained state management
- Extensible inheritance hierarchy
- Comprehensive unit testing
- Clean separation from player physics

#### State Management

State-based architecture with clean separation:

```
states/
├── base.py              # Abstract base state
├── gameplay/
│   ├── play.py          # Main gameplay state
│   ├── pause.py         # Pause menu
│   └── gameover.py      # Game over screen
├── menus/
│   ├── menu.py          # Main menu
│   ├── settings_state.py
│   ├── controls_viewer.py
│   └── help_state.py
└── meta/
    ├── unlocks.py       # Ability unlock screen
    ├── highscores.py    # High score display
    └── name_entry.py    # Player name input
```

---

## Development Status

**Current Progress: ~30% Complete** (Updated: 2025-11-17)

### Completed Systems

- Core movement and physics engine
- Procedural level generation (fully modularized)
- Modular ability system (8 abilities implemented)
- Power-up system (SpeedBoost, TripleJump, CoinMagnet)
- Comprehensive unit tests for abilities and level generation
- Data-driven controls system with viewer UI
- High score tracking and save/load system
- Complete design documentation and refactoring roadmap
- State-based game architecture

### In Active Development

- Combat system (player attacks, damage mechanics)
- Enemy AI and behaviors (Patroller, Flyer, Charger, etc.)
- Ability orb collection mechanics and unlock UI
- Extended abilities (6 more planned)
- Integration tests for ability combinations
- Visual effects system (particles, lighting)

### Planned Features

- **12+ Enemy Types** - From basic patrollers to teleporting advanced enemies
- **5 Boss Battles** - Multi-phase boss fights with unique mechanics
- **RPG Elements** - Stats, leveling, equipment, skill trees
- **Campaign Mode** - World map, story, quests, NPCs
- **Game Modes** - Time Trial, Survival, Endless, Boss Rush
- **Audio System** - Sound effects and music
- **Visual Polish** - Particle effects, lighting, weather systems

See [`docs/IMPLEMENTATION_STATUS.md`](docs/IMPLEMENTATION_STATUS.md) for detailed progress tracking.

---

## Documentation

Comprehensive design documentation available in the `docs/` directory:

- **[IMPLEMENTATION_STATUS.md](docs/IMPLEMENTATION_STATUS.md)** - Current progress tracker
- **[ABILITY_UNLOCK_SYSTEM.md](docs/ABILITY_UNLOCK_SYSTEM.md)** - Collectible-based progression design
- **[ABILITIES_SPECIFICATION.md](docs/ABILITIES_SPECIFICATION.md)** - Complete ability specifications (14 planned)
- **[ENEMIES_SPECIFICATION.md](docs/ENEMIES_SPECIFICATION.md)** - Enemy types and behaviors
- **[POWERUPS_COLLECTIBLES.md](docs/POWERUPS_COLLECTIBLES.md)** - Power-up and collectible systems
- **[DEBUFFS_STATUS_EFFECTS.md](docs/DEBUFFS_STATUS_EFFECTS.md)** - Status effect mechanics
- **[REFACTORING_ROADMAP.md](docs/REFACTORING_ROADMAP.md)** - Architecture evolution plan

Additional planning documents:

- **[MASTER_PLAN.md](MASTER_PLAN.md)** - Single source of truth for development
- **[NEXT_STEPS_CHECKLIST.md](NEXT_STEPS_CHECKLIST.md)** - Immediate next steps
- **[ABILITY_INTEGRATION_GUIDE.md](ABILITY_INTEGRATION_GUIDE.md)** - How to add new abilities

---

## Testing

The project includes comprehensive unit tests for core systems:

```bash
# Run all tests
python -m pytest tests/

# Run specific test suites
python -m pytest tests/test_abilities.py
python -m pytest tests/test_maze_generator.py
python -m pytest tests/test_decorations.py
```

**Test Coverage:**
- Ability system (913 lines of tests)
- Level generation (maze, decorations, entity placement)
- Control system validation
- Integration tests for ability combinations

---

## Contributing

This is a prototype project currently in active development. The codebase is designed with modularity and extensibility in mind:

- **Clean separation of concerns** - Each system is independently testable
- **Base class architecture** - Easy to extend with new abilities, enemies, power-ups
- **Comprehensive documentation** - Design specs and implementation guides
- **Test infrastructure** - Unit and integration tests for core systems

---

## Technical Highlights

### What Makes This Project Special?

1. **Modular Ability System** - Self-contained ability classes with base class inheritance
2. **Procedural Generation** - Multi-stage level generation with ability-aware challenges
3. **Data-Driven Design** - Configuration via JSON (controls, abilities, level settings)
4. **State-Based Architecture** - Clean separation between game states
5. **Test Coverage** - Comprehensive unit tests for critical systems
6. **Extensible Design** - Easy to add new abilities, enemies, and mechanics
7. **Performance Optimization** - Optimized rendering and collision systems
8. **Advanced Movement Mechanics** - Coyote time, jump buffering, input locking

### Code Quality

- **Type hints** (in progress) for better IDE support
- **Docstrings** with detailed explanations
- **Modular packages** for maintainability
- **Clear naming conventions**
- **Separation of concerns** throughout architecture

---

## License

This project is currently unlicensed. All rights reserved.

---

## Development Roadmap

### Immediate Next Steps

1. **Combat System Integration** - Integrate sword attack and basic melee
2. **First Enemy Implementation** - Patroller enemy with basic AI
3. **Ability Orb Collection** - Complete the unlock mechanic
4. **Visual Effects Foundation** - Particle system for abilities

### Long-term Vision

- Full RPG progression system
- Campaign mode with story
- Multiple game modes
- Advanced enemy AI
- Boss battles
- Comprehensive audio system
- Visual polish (particles, lighting, weather)

---

## Acknowledgments

Built with **Pygame** - the Python game development framework that makes this all possible.

Developed with a focus on **clean architecture**, **extensibility**, and **player experience**.

---

**Status**: Active Development | **Version**: Beta Prototype | **Python**: 3.7+ | **Engine**: Pygame 2.0+

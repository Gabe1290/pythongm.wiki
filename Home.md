# PyGameMaker IDE

**A visual game development environment inspired by GameMaker 7.0**

PyGameMaker is an open-source IDE that makes 2D game creation accessible through visual block-based programming (Google Blockly) and an event-action system. Create games without deep programming knowledge, then export them to Windows, Linux, HTML5, or mobile platforms.

---

## Features at a Glance

| Feature | Description |
|---------|-------------|
| **Visual Programming** | Drag-and-drop coding with Google Blockly 12.x |
| **Event-Action System** | GameMaker 7.0 compatible event-driven logic |
| **Multi-Platform Export** | Windows EXE, HTML5, Linux, Kivy (mobile/desktop) |
| **Asset Management** | Sprites, sounds, backgrounds, fonts, and rooms |
| **Multi-Language UI** | English, French, German, Italian, Spanish, Portuguese, Russian, Chinese, Ukrainian, Japanese |
| **Extensible** | Plugin system for custom events and actions |

---

## Getting Started

### System Requirements

- **Python** 3.10 or higher
- **Operating System:** Windows, Linux, or macOS

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/pygm2.git
   cd pygm2
   ```

2. Create a virtual environment (recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # Linux/macOS
   # or
   venv\Scripts\activate     # Windows
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Run PyGameMaker:
   ```bash
   python main.py
   ```

---

## Core Concepts

### Objects
Game entities with sprites, properties, and behaviors. Each object can have multiple events with associated actions.

### Events
Triggers that execute actions when specific conditions occur:
- **Create** - When an instance is created
- **Step** - Every frame (typically 60 FPS)
- **Draw** - Custom rendering phase
- **Destroy** - When an instance is destroyed
- **Keyboard** - Key press, release, or held
- **Mouse** - Clicks, movement, enter/leave
- **Collision** - When instances touch
- **Alarm** - Countdown timers (12 available)

### Actions
Operations performed when events trigger. 80+ built-in actions for:
- Movement and physics
- Drawing and sprites
- Score, lives, and health
- Sound and music
- Instance and room management

### Rooms
Game levels where you place object instances, set backgrounds, and define the play area.

---

## Visual Programming with Blockly

PyGameMaker integrates Google Blockly for visual programming. Blocks are organized into categories:

- **Events** - Create, Step, Draw, Keyboard, Mouse
- **Movement** - Speed, direction, position, gravity
- **Timing** - Alarms and delays
- **Drawing** - Shapes, text, sprites
- **Score/Lives/Health** - Game state tracking
- **Instance** - Create and destroy objects
- **Room** - Navigation and management
- **Values** - Variables and expressions
- **Sound** - Audio playback
- **Output** - Debug and display

---

## Export Options

### Windows EXE
Standalone Windows executables using PyInstaller. No Python required on the target machine.

### HTML5
Single-file web games that run in any modern browser. Compressed with gzip for fast loading.

### Linux
Native Linux executables for Python 3.10+ environments.

### Kivy
Cross-platform apps for mobile (iOS/Android) and desktop via Buildozer.

---

## Project Structure

```
pygm2/
├── core/           # IDE core systems
├── editors/        # Object and room editors
├── dialogs/        # UI dialogs
├── widgets/        # UI components
├── export/         # Platform exporters
├── runtime/        # Game engine
├── events/         # Event/action definitions
├── plugins/        # Extensible actions
├── translations/   # Language files
└── docs/           # Documentation
```

---

## Wiki Contents

- [[Getting Started]] - First steps with PyGameMaker
- [[Creating Your First Game]] - Tutorial walkthrough
- [[Object Editor]] - Working with game objects
- [[Room Editor]] - Designing levels
- [[Events and Actions]] - Game logic reference
- [[Visual Programming]] - Using Blockly blocks
- [[Exporting Games]] - Build for different platforms
- [[Plugin Development]] - Extend PyGameMaker
- [[Translation Guide]] - Contribute translations
- [[FAQ]] - Frequently asked questions

---

## Contributing

Contributions are welcome! See our contributing guidelines for:
- Bug reports and feature requests
- Code contributions
- Translations
- Documentation improvements

---

## License

PyGameMaker is licensed under the **GNU General Public License v3 (GPLv3)**.

Copyright (c) 2024-2025 Gabriel Thullen

---

## Links

- [GitHub Repository](https://github.com/YOUR_USERNAME/pygm2)
- [Issue Tracker](https://github.com/YOUR_USERNAME/pygm2/issues)
- [Releases](https://github.com/YOUR_USERNAME/pygm2/releases)

# OriAnd‑Cheats

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-e11d48?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-0284c7?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-9333ea?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-65a30d?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a> <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-0891b2?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a>
</div>

> A clean, extensible toolkit that lets you interact with the Ori‑And‑The‑Blind‑Forest game
> through a well‑structured API, providing data‑driven insights, custom rendering, and
> automated gameplay flows.

---

## Design Goals

The core ambition behind **OriAnd‑Cheats** is to give the community a single, maintainable
codebase that can be used for a variety of purposes:

| Goal | Why it matters | How we achieve it |
|------|----------------|-------------------|
| **Modular architecture** | Allows contributors to drop in new modules without touching the core. | The repository is split into *core*, *plugins*, and *tests* folders, each with its own public interface. |
| **Zero‑dependency runtime** | Keeps the tool lightweight and portable across Linux, macOS, and Windows. | All heavy lifting is done in pure Python with optional compiled extensions that are only loaded when required. |
| **High‑quality documentation** | Reduces onboarding time for new contributors. | Every public function is fully typed, documented, and accompanied by unit tests. |
| **Robust error handling** | Prevents crashes when interacting with a complex game engine. | Centralised exception hierarchy, graceful fallbacks, and detailed logging. |
| **Extensibility** | Enables researchers, modders, and players to add new features. | Plugin API exposes hooks for input handling, rendering, and state inspection. |

---

## Project Layout Tree

```
OriAnd-Cheats/
├── README.md
├── LICENSE
├── requirements.txt
├── .gitignore
├── src/
│ ├── __init__.py
│ ├── core/
│ │ ├── __init__.py
│ │ ├── engine.py # Core engine wrapper
│ │ ├── state.py # Game state representation
│ │ ├── logger.py # Centralised logging
│ │ └── exceptions.py # Custom exception types
│ ├── plugins/
│ │ ├── __init__.py
│ │ ├── base.py # Base plugin class
│ │ ├── input_plugin.py # Keyboard / gamepad support
│ │ ├── render_plugin.py # On‑screen overlay
│ │ └── analytics_plugin.py
│ └── utils/
│ ├── __init__.py
│ ├── config.py # Configuration loader
│ └── helpers.py
├── tests/
│ ├── __init__.py
│ ├── test_engine.py
│ ├── test_state.py
│ └── test_plugins.py
└── docs/
    └── usage.md
```

---

## How It Works

### 1. Engine Wrapper (`core/engine.py`)

The engine wrapper abstracts the low‑level communication with the running game.
It opens a shared memory segment, listens for frame updates, and exposes an
`Engine` object that yields a `Frame` instance on every tick.
The wrapper is built on top of the `ctypes` and `multiprocessing` modules, so
it requires no external binaries.

### 2. State Representation (`core/state.py`)

Every frame is parsed into a `GameState` dataclass that holds:

- Player position, velocity, and animation state
- Current level and region identifiers
- Active power‑ups and their timers
- NPC locations and AI states
- Environmental triggers (e.g., water currents, wind gusts)

The parser is designed to be tolerant of missing data; if a field is unavailable,
it defaults to `None` and logs a warning.

### 3. Plugin System (`plugins/`)

Plugins are discovered by importing all modules in the `plugins` package
and calling their `register()` function.
The base class (`plugins/base.py`) defines three hooks:

| Hook | Purpose | Example |
|------|---------|---------|
| `on_frame(state: GameState)` | Called after every frame | Render overlay, log analytics |
| `on_input(event)` | Intercepts user input | Block or modify key presses |
| `on_error(exc: Exception)` | Handles unexpected errors | Graceful shutdown |

Because plugins are isolated, one can enable an *analytics* plugin that records
player path traces, or a *render* plugin that draws a minimap directly onto the
screen.

### 4. Configuration (`utils/config.py`)

The tool reads a YAML file (`config.yaml`) located in the repository root.
Users can enable or disable plugins, set logging levels, and tweak performance
parameters such as frame‑capture frequency.

```yaml
plugins:
 - input_plugin
 - render_plugin
 - analytics_plugin
logging:
 level: INFO
capture:
 fps: 60
```

---

## Extending the Tool

### Adding a New Plugin

1. **Create a module** inside `src/plugins/` (e.g., `my_plugin.py`).
2. **Import the base class**:

   ```python
 from .base import PluginBase
   ```

3. **Implement the hooks** you need:

   ```python
 class MyPlugin(PluginBase):
       def on_frame(self, state):
           # Your logic here
   ```

4. **Register the plugin**:

   ```python
 def register():
       return MyPlugin()
   ```

5. **Add the module name** to `config.yaml` under `plugins`.

### Writing Unit Tests

All tests live in the `tests/` directory.
Use `pytest` to run them:

```bash
pip install -r requirements.txt
pytest
```

Each test file should:

- Import the component under test
- Use fixtures to create a mock `GameState`
- Assert expected outcomes

### Contributing Guidelines

1. **Branch from `main`.**
2. **Follow PEP 8** and run `flake8` before committing.
3. **Add documentation** to any new public function.
4. **Submit a pull request** with a clear description of your changes.

---

## Frequently Asked Questions

| Question | Answer |
|----------|--------|
| **How do I start the tool?** | Run `python -m src.core.engine` from the repository root. |
| **Can I use it on macOS?** | Yes, the pure‑Python core is cross‑platform. On macOS, you may need to grant accessibility permissions for the overlay plugin. |
| **Is the tool safe?** | The repository only interacts with the game's memory in a read‑only fashion and does not modify any code or data. |
| **What if I encounter a crash?** | Check the `logs/` directory for stack traces. You can also enable `DEBUG` logging in `config.yaml` for more detail. |
| **Can I use the plugin API for research?** | Absolutely. The API is designed to expose the game state in a clean, typed manner. |

---

## License

This project is licensed under the **MIT License**.
See the included `LICENSE` file for the full text.

---

*Feel free to reach out via issues or pull requests if you have ideas, bugs, or feature requests. Happy coding!*

---
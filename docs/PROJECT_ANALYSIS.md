# Project Analysis: Red Text Editor

This document provides an analytical breakdown of the Red text editor project structure, dependencies, and architecture.

## Project Summary

| Attribute | Value |
|-----------|-------|
| **Name** | Red (tedit) |
| **Type** | Terminal Text Editor |
| **Language** | C++23 |
| **UI Library** | ncurses |
| **Build System** | CMake |
| **License** | MIT |

## Directory Structure Analysis

```
code editor red/
├── assets/                    # Static resources
│   └── file.txt               # Default sample file (empty)
├── src/                       # Source code
│   ├── Main.cpp               # Application entry point
│   ├── pch.hpp                # Precompiled headers
│   ├── editor/                # Core editor components
│   │   ├── Editor.hpp/cpp     # Main editor orchestrator
│   │   ├── Cursor.hpp/cpp     # Cursor position tracking
│   │   ├── modes/             # Modal state implementations
│   │   │   ├── Mode.hpp/cpp   # Abstract mode interface
│   │   │   ├── NormalMode.hpp/cpp    # Navigation mode
│   │   │   ├── InsertMode.hpp/cpp    # Text insertion mode
│   │   │   ├── CommandMode.hpp/cpp   # Command entry mode
│   │   │   └── EditOperator.hpp      # Edit operations (delete, etc.)
│   │   ├── buffer/            # Buffer implementations
│   │   │   ├── IBuffer.hpp    # Buffer interface
│   │   │   ├── TextBuffer.hpp/cpp     # Text editing buffer
│   │   │   ├── DirectoryBuffer.hpp/cpp # File explorer buffer
│   │   │   ├── IBufferSource.hpp      # Source abstraction
│   │   │   ├── FileBufferSource.hpp/cpp  # File I/O
│   │   │   ├── MemoryBufferSource.hpp/cpp # In-memory buffer
│   │   │   ├── IEditBuffer.hpp      # Edit interface
│   │   │   ├── ISaveableBuffer.hpp  # Save interface
│   │   │   └── ISelectableBuffer.hpp # Selection interface
│   │   └── command_line/      # Command line system
│   │       ├── CommandLineController.hpp/cpp
│   │       ├── CommandLineParser.hpp/cpp
│   │       ├── ParsedCommand.hpp
│   │       └── CommandType.hpp
│   ├── actions/               # Action implementations
│   │   ├── Action.hpp         # Action interface (Command pattern)
│   │   ├── InsertCharAction.hpp/cpp
│   │   ├── BackspaceAction.hpp/cpp
│   │   ├── DeleteCharAction.hpp/cpp
│   │   ├── MoveMotionAction.hpp/cpp
│   │   ├── ChangeToModeAction.hpp/cpp
│   │   ├── SaveBufferAction.hpp/cpp
│   │   └── ... (other actions)
│   ├── motions/               # Cursor movement implementations
│   │   ├── IMotion.hpp        # Motion interface
│   │   ├── UpMotion.hpp/cpp
│   │   ├── DownMotion.hpp/cpp
│   │   ├── LeftMotion.hpp/cpp
│   │   ├── RightMotion.hpp/cpp
│   │   ├── LineStartMotion.hpp/cpp
│   │   └── LineEndMotion.hpp/cpp
│   ├── platform/
│   │   └── terminal/          # Terminal abstraction
│   │       ├── Terminal.hpp/cpp
│   │       ├── CursorShape.hpp
│   │       ├── DrawCall.hpp
│   │       ├── TextStyle.hpp
│   │       └── ColorRGB.hpp
│   ├── rendering/             # Rendering system
│   │   └── Renderer.hpp/cpp     # ncurses drawing logic
│   └── core/
│       └── Bimap.hpp          # Bidirectional map utility
├── tests/                     # Test suite (Catch2)
│   ├── editor/                # Editor tests
│   ├── buffer/                # Buffer tests
│   ├── motions/               # Motion tests
│   └── command_line/          # Command line tests
├── vendor/                    # Vendored dependencies
│   └── tree_sitter_cpp/       # tree-sitter for C++ syntax
├── CMakeLists.txt             # CMake configuration
├── LICENSE                    # MIT license
└── .clang-tidy                # Clang-tidy configuration
```

## Dependencies

| Dependency | Version/Notes | Usage |
|------------|---------------|-------|
| **CMake** | >= 3.21 | Build system |
| **ncurses** | Required | Terminal UI library |
| **tree-sitter** | vendored | Syntax highlighting (optional) |
| **Catch2** | v3.8.1 | Testing framework (fetched via CMake) |

## Core Class Analysis

### Editor.hpp (src/editor/Editor.hpp:1-97)

The central orchestrator class that manages the entire editor state:

**Responsibilities:**
- Buffer management (open/close/switch)
- Mode management (change current mode)
- Cursor positioning and visibility
- Command line activation
- Text editing operations (insert, delete, newline)

**Key Methods:**
- `handle_key(int)` - Routes key presses to mode
- `should_close()` / `close()` - Quit handling
- `save_buffer()` - Persist buffer to disk
- `move_*` - Cursor navigation shortcuts
- `change_mode()` - Mode transitions

### Renderer.hpp/cpp (src/rendering/Renderer.hpp:1-29)

Handles all ncurses drawing operations:

**Responsibilities:**
- Render text content with proper scrolling
- Draw line number gutter
- Render status bar at bottom
- Render command line input
- Track top row for viewport scrolling

### Terminal.hpp/cpp (src/platform/terminal/Terminal.hpp)

Singleton terminal manager:

**Responsibilities:**
- ncurses initialization
- Non-blocking key reading
- Terminal dimensions
- Cursor shape management

### Mode System

Three mode implementations extending the abstract Mode:

1. **NormalMode** - Navigation and operator-pending state
2. **InsertMode** - Text input state
3. **CommandMode** - Command-line entry state

### Buffer Hierarchy

```
IBuffer (base interface)
├── TextBuffer (text editing)
│   ├── IEditBuffer mixin (editing operations)
│   └── ISaveableBuffer mixin (save capability)
└── DirectoryBuffer (file explorer)
    └── ISelectableBuffer mixin (selection handling)
```

### Command Pattern System

All actions implement `IAction`:

| Action | Purpose |
|--------|---------|
| `InsertCharAction` | Insert character |
| `BackspaceAction` | Delete before cursor |
| `DeleteCharAction` | Delete under cursor |
| `NewlineAction` | Insert newline |
| `MoveMotionAction` | Execute motion |
| `ChangeToModeAction` | Mode transition |
| `SaveBufferAction` | Save current buffer |
| `CloseAction` | Close buffer |

## Data Flow

```
User Keypress
     │
     ▼
Terminal::read_key()
     │
     ▼
Editor::handle_key()
     │
     ▼
Mode::map_action() ──► IAction
     │                     │
     │                     ▼
     │              Action::execute(Editor&)
     │                     │
     │                     ▼
     └──────────────► Editor state change
                          │
                          ▼
                   Renderer::render()
                          │
                          ▼
                      ncurses output
```

## Key Features Implementation

| Feature | Files Involved |
|---------|----------------|
| Modal editing | `modes/Mode.hpp`, all Mode implementations |
| File editing | `buffer/TextBuffer.cpp`, `buffer/FileBufferSource.cpp` |
| Directory explorer | `buffer/DirectoryBuffer.cpp` |
| Command parsing | `command_line/CommandLineParser.cpp` |
| Cursor movement | `motions/*`, `Cursor.cpp` |
| Syntax highlighting | `vendor/tree_sitter_cpp/` (integrated) |

## Compilation Flags

From CMakeLists.txt:
- `-Wall -Wextra -Wpedantic` - Warning flags
- `-fsanitize=address -fsanitize=undefined` - Debug sanitizers (Linux)

## Testing Structure

Each test directory mirrors the source structure:

```
tests/
├── editor/
│   ├── BasicEditorText.cpp
│   ├── CursorTests.cpp
│   └── MultiBufferTests.cpp
├── buffer/
│   ├── TextBufferTests.cpp
│   ├── MemoryBufferSourceTests.cpp
│   └── DirectoryBufferTests.cpp
├── motions/
│   └── MotionTests.cpp
└── command_line/
    ├── CommandLineParserTests.cpp
    └── CommandLineControllerTests.cpp
```

## Code Statistics

- **Source Files**: ~60+ .cpp/.hpp files
- **Test Files**: 10+ test files
- **Build System**: Single CMakeLists.txt
- **Dependencies**: 2 external (ncurses, Catch2) + 1 vendored (tree-sitter)

## Architecture Strengths

1. **Clean Separation**: UI (Renderer), logic (Editor), and data (Buffer) are decoupled
2. **Extensible**: New modes, buffers, and actions can be added easily
3. **Testable**: Command pattern and pure functions enable unit testing
4. **Modern C++**: Uses C++23 features, smart pointers, concepts

## Potential Improvements

1. More buffer types (undo/redo, read-only)
2. Plugin system for extensibility
3. Configuration file support
4. Search/replace functionality
5. Multiple cursor support
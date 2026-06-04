# Red Text Editor

A modal terminal text editor built with C++23 and ncurses, inspired by Vim's keyboard-driven workflow.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Building](#building)
- [Running](#running)
- [Usage](#usage)
- [Development Guide](#development-guide)

## Overview

Red is a terminal-based text editor that implements a modal editing workflow. It provides multiple editing modes (Normal, Insert, Command) similar to Vim, where different keys perform different actions depending on the current mode. The editor uses ncurses for terminal rendering and tree-sitter for syntax highlighting capabilities.

## Features

- **Modal Editing Workflow**: Three modes - Normal, Insert, and Command
- **Terminal Interface**: Built on ncurses library
- **Text Buffers**: Multiple file buffer support with tabbed interface
- **Directory Explorer**: Navigate filesystem within the editor
- **Command Line**: Execute commands (`:w`, `:q`, `:o`, etc.)
- **Cursor Management**: Visual cursor positioning with mode-specific shapes

## Architecture

### Core Components

```
┌───────────────────────────────────────────────────────────┐
│                        Editor                              │
│  ┌──────────────┐  ┌──────────────┐  ┌────────────────┐ │
│  │   Modes      │  │   Buffers    │  │ Command Line   │ │
│  │ (NormalMode  │  │ (TextBuffer, │  │(CommandLine-   │ │
│  │ InsertMode,  │  │ Directory-   │  │ Controller)    │ │
│  │ CommandMode) │  │ Buffer)      │  │                │ │
│  └──────────────┘  └──────────────┘  └────────────────┘ │
└───────────────────────────────────────────────────────────┘
         │                    │                    │
         ▼                    ▼                    ▼
  ┌────────────┐      ┌────────────┐      ┌───────────────┐
  │ Renderer   │──────► Terminal   │◄──────│ Key Handling  │
  │ (ncurses)  │      │ (curses)   │      │               │
  └────────────┘      └────────────┘      └───────────────┘
```

### Key Class Relationships

- **Editor**: Core orchestrator managing buffers, modes, and state
- **Renderer**: Handles all ncurses drawing operations
- **Terminal**: Singleton managing terminal state and input
- **Mode**: Abstract base class for NormalMode, InsertMode, CommandMode
- **IBuffer**: Abstract interface for TextBuffer and DirectoryBuffer
- **IAction**: Command pattern for all editor actions
- **IMotion**: Movement operations for cursor navigation

## Building

### Requirements

- **CMake** 3.21 or newer
- **C++23-capable compiler** (GCC 13+, Clang 16+, or MSVC 19.35+)
- **ncurses** library
- **tree-sitter** (included as vendored dependency)

### Linux (Debian/Ubuntu)

```bash
sudo apt install build-essential cmake libncurses-dev
```

### macOS

```bash
brew install cmake ncurses
```

### Windows

Use WSL or install ncurses via vcpkg/MSYS2.

### Build Commands

```bash
# Configure the project
cmake -S . -B build

# Build the executable
cmake --build build

# Run tests
./build/tedit_tests
```

## Running

After building, run the editor:

```bash
./build/tedit
```

By default, the editor opens `assets/file.txt`. You can open a specific file:

```bash
./build/tedit path/to/your/file.txt
```

## Usage

### Modes

| Mode | Key | Description |
|------|-----|-------------|
| Normal | `Esc` | Navigation and commands |
| Insert | `i` | Text insertion |
| Command | `:` | Command execution |

### Normal Mode Keybindings

| Key | Action |
|-----|--------|
| `i` | Enter Insert mode |
| `h` | Move cursor left |
| `j` | Move cursor down |
| `k` | Move cursor up |
| `l` | Move cursor right |
| `0` | Move to start of line |
| `$` | Move to end of line |
| `:` | Enter Command mode |
| `x` | Delete character under cursor |
| `d` + motion | Delete with motion |

### Command Mode Commands

| Command | Description |
|---------|-------------|
| `:w` | Save current buffer |
| `:w filename` | Save buffer as filename |
| `:q` | Close current buffer |
| `:qw` | Save and close |
| `:o path` | Open file at path |
| `:o` | Open directory explorer |
| `:qa` | Close all buffers (quit) |

### Insert Mode

In Insert mode, characters are typed normally. Press `Esc` to return to Normal mode.

## Development Guide

### Project Structure

```
src/
├── Main.cpp                          # Entry point
├── pch.hpp                           # Precompiled headers
├── editor/
│   ├── Editor.hpp/cpp               # Main editor class
│   ├── Cursor.hpp/cpp               # Cursor position management
│   ├── modes/
│   │   ├── Mode.hpp/cpp             # Mode interface
│   │   ├── NormalMode.hpp/cpp       # Normal mode implementation
│   │   ├── InsertMode.hpp/cpp       # Insert mode implementation
│   │   └── CommandMode.hpp/cpp        # Command mode implementation
│   ├── buffer/
│   │   ├── IBuffer.hpp              # Buffer interface
│   │   ├── TextBuffer.hpp/cpp       # Text editing buffer
│   │   ├── DirectoryBuffer.hpp/cpp  # File system browser
│   │   └── sources/                 # Buffer loading/saving implementations
│   └── command_line/
│       ├── CommandLineController.hpp/cpp
│       └── CommandLineParser.hpp/cpp
├── actions/                         # Action implementations
│   └── Action.hpp                    # Action interface
├── motions/                         # Motion implementations
├── platform/
│   └── terminal/                   # Terminal abstraction
└── rendering/
    └── Renderer.hpp/cpp              # ncurses rendering

tests/
├── editor/                           # Editor tests
├── motions/                        # Motion tests
├── buffer/                         # Buffer tests
└── command_line/                   # Command line tests
```

### Design Patterns Used

1. **Command Pattern**: `IAction` interface with concrete actions
2. **Strategy Pattern**: Different `Mode` implementations
3. **Template Method**: `IBuffer` with specialized buffer types
4. **Singleton**: `Terminal::get_instance()` for terminal access
5. **Dependency Injection**: Buffer sources injected into TextBuffer

### Adding New Features

1. Add action class in `src/actions/`
2. Map key to action in the appropriate Mode class
3. Add tests in `tests/` directory
4. Re-run CMake to include new files automatically

### Running Tests

```bash
./build/tedit_tests
# or with CTest
cd build && ctest
```

## License

This project is available under the [MIT License](LICENSE).
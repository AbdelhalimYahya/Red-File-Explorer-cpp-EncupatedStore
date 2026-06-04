# Building a Modal Terminal Text Editor - Developer Guide

This guide explains how to build a text editor like Red from scratch, covering the architecture, key design decisions, and implementation patterns.

## Table of Contents

1. [Core Architecture](#core-architecture)
2. [Key Components](#key-components)
3. [Implementation Steps](#implementation-steps)
4. [Design Patterns Used](#design-patterns-used)
5. [Technology Stack](#technology-stack)

## Core Architecture

A modal terminal text editor follows this high-level architecture:

```
┌─────────────────────────────────────────────────────────┐
│                    Main Loop                            │
│  ┌─────────────────────────────────────────────────┐  │
│  │                 Editor Class                       │  │
│  │  ┌─────────┐  ┌─────────┐  ┌──────────────────┐ │  │
│  │  │  Mode   │  │ Buffer  │  │ Cursor & State   │ │  │
│  │  └─────────┘  └─────────┘  └──────────────────┘ │  │
│  └─────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
         │              │
         ▼              ▼
  ┌────────────┐  ┌────────────┐
  │ Renderer   │  │ Terminal   │
  │ (ncurses)  │  │ (input)    │
  └────────────┘  └────────────┘
```

## Key Components

### 1. Editor Class (Core Controller)

The Editor is the central orchestrator that manages:

- **Buffers**: Each file opened in the editor (tabs)
- **Modes**: Current editing mode (Normal, Insert, Visual)
- **Cursor**: Position tracking
- **State**: Whether to quit, current line, etc.

```cpp
class Editor {
    vector<unique_ptr<IBuffer>> m_buffers;  // Open files
    size_t m_buffer_idx;                    // Current buffer index
    unique_ptr<Mode> m_mode;                // Current mode
    Cursor* m_cursor;                      // Cursor reference
    bool m_should_close;                   // Exit flag
};
```

### 2. Mode System (Strategy Pattern)

Modes determine how keystrokes are interpreted:

```cpp
class Mode {
    virtual string get_name() = 0;
    virtual unique_ptr<IAction> map_action(int key) = 0;
    virtual CursorShape get_cursor_shape() = 0;
}
```

- **NormalMode**: Navigation and commands (like Vim)
- **InsertMode**: Text insertion
- **CommandMode**: Command-line input

### 3. Buffer System (Interface Segregation)

Buffers handle file content:

```cpp
class IBuffer {
    virtual string_view line(int row) const = 0;
    virtual int line_count() const = 0;
    virtual string get_name() const = 0;
}
```

- **TextBuffer**: Regular file editing
- **DirectoryBuffer**: File explorer view

### 4. Action System (Command Pattern)

Every keystroke maps to an action:

```cpp
class IAction {
    virtual void execute(Editor&) = 0;
}
```

Examples: `InsertCharAction`, `MoveMotionAction`, `SaveBufferAction`

### 5. Motion System

Motions are specialized actions for cursor movement:

```cpp
class IMotion {
    virtual void execute(Editor&) = 0;
}
```

Examples: `UpMotion`, `DownMotion`, `LeftMotion`, `RightMotion`

### 6. Renderer (View Layer)

Handles all terminal drawing using ncurses:

- Draws text content
- Renders cursor position
- Shows status bar and command line
- Line number gutter

## Implementation Steps

### Step 1: Set Up Terminal Interface

```cpp
// Terminal singleton for ncurses initialization
class Terminal {
    static Terminal& get_instance();
    int read_key();  // Non-blocking key input
    int get_height();
    int get_width();
    void set_cursor_shape(CursorShape);
};
```

Initialize ncurses in constructor:
```cpp
initscr();    // Start ncurses
cbreak();     // Line buffering off
noecho();     // Don't echo input
keypad(stdscr, TRUE);  // Enable function keys
```

### Step 2: Create Cursor Class

```cpp
struct Cursor {
    int row { 0 };
    int col { 0 };
    bool is_at_beginning() const;
};
```

### Step 3: Implement Editor Loop

```cpp
int main() {
    Editor editor;
    Renderer renderer;

    while (!editor.should_close()) {
        renderer.render(editor);
        editor.handle_key(Terminal::get_instance().read_key());
    }
}
```

### Step 4: Build Mode System

Create the abstract Mode interface, then implement:

1. **NormalMode** - Default mode with navigation keybindings
2. **InsertMode** - For text input
3. **CommandMode** - For `:` commands

### Step 5: Create Buffer Hierarchy

1. **IBuffer**: Base interface with `line()` and `line_count()`
2. **IEditBuffer**: Adds `insert_char()`, `erase_char()`
3. **TextBuffer**: Concrete implementation using `IBufferSource`
4. **DirectoryBuffer**: File system browser

### Step 6: Implement Buffer Sources

For loading/saving files:

```cpp
class IBufferSource {
    virtual void write(string_view data) = 0;  // Save to file
    virtual string read() = 0;                  // Load from file
    virtual string get_buffer_name() = 0;
}
```

- **FileBufferSource**: Reads/writes files
- **MemoryBufferSource**: In-memory buffers

### Step 7: Add Command Line Parser

Parse commands like `:w`, `:q`, `:o file.txt`:

```cpp
enum class CommandType {
    Write, Quit, Open, OpenExplorer,
    WriteAll, WriteQuit, QuitAll
};

class CommandLineParser {
    optional<ParsedCommand> parse();
};
```

## Design Patterns Used

| Pattern | Purpose | Example |
|---------|---------|---------|
| Command | Encapsulate actions | `IAction` → `InsertCharAction` |
| Strategy | Switchable behavior | `Mode` variants |
| Template Method | Interface with hooks | `IBuffer` derivatives |
| Singleton | One terminal instance | `Terminal::get_instance()` |
| Dependency Injection | Flexible buffer loading | `IBufferSource` injection |

## Technology Stack

| Component | Technology | Purpose |
|-----------|------------|---------|
| Build System | CMake | Cross-platform builds |
| Language | C++23 | Modern features |
| Terminal UI | ncurses | Terminal rendering |
| Testing | Catch2 | Unit testing framework |
| Syntax Highlighting | tree-sitter | (Optional extension) |

## Key Design Decisions

1. **Modal Editing**: Separates navigation from text input
2. **Action-based**: Each keypress is a command object
3. **Buffer Abstraction**: Separates content from storage
4. **Renderer Decoupling**: Editor doesn't know about ncurses directly
5. **Friend Classes**: Renderer accesses Editor's private state

## Extending the Editor

To add a new feature:

1. **New Key Binding**: Add action in `Mode::map_action()`
2. **New Action**: Create class inheriting from `IAction`
3. **New Buffer Type**: Inherit `IBuffer` and implement interface
4. **New Mode**: Inherit `Mode` and register in Editor

## Testing Strategy

Tests are organized by component in `tests/` directory:

- `tests/editor/` - Editor logic tests
- `tests/buffer/` - Buffer functionality
- `tests/motions/` - Movement tests
- `tests/command_line/` - Command parsing

Run with: `./build/tedit_tests`
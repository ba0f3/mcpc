# Project Structure

## Root Directory Layout
```
mcp-cli/
├── .git/                 # Git repository metadata
├── .github/              # GitHub workflows and templates
├── .gitignore           # Git ignore rules (excludes mcp-cli binary)
├── .kiro/               # Kiro IDE configuration and steering
├── .vscode/             # VS Code workspace settings
├── AGENTS.md            # Detailed agent instructions for AI assistants
├── README.md            # Project documentation and usage guide
├── go.mod               # Go module definition
├── go.sum               # Go module checksums
├── main                 # Compiled binary (gitignored)
├── main.go              # Single-file application containing all logic
```

## Code Organization

### Single File Architecture
All application logic resides in `main.go` following these sections:
- **CLI Setup**: Cobra command definitions and flags
- **Transport Handlers**: stdio, SSE, and HTTP connection logic
- **TUI Models**: Bubble Tea model, view, and update functions
- **State Management**: AppModel struct and state transitions
- **Helper Functions**: Utility functions for parsing and formatting

### Key Structs
- `AppModel`: Central state container for the entire TUI
- `item`, `resourceItem`, `promptItem`: List item implementations
- `headerTransport`: Custom HTTP transport for header injection

### State Management
- `viewState` enum: Controls which TUI view is active
- `focusedPanel` enum: Manages focus between main and debug panels
- All state changes flow through the `Update` function

## Configuration Files
- **go.mod**: Defines module path and Go version requirements
- **AGENTS.md**: Comprehensive development guidelines for AI assistants
- **.gitignore**: Excludes compiled binary from version control

## Development Patterns
- **Monolithic Design**: Single file contains complete application
- **Functional Updates**: State changes via pure functions in Update method
- **Immutable Rendering**: View function generates UI from current state
- **Command Pattern**: Async operations via tea.Cmd returns
# Technology Stack

## Language & Runtime
- **Go 1.24.3**: Primary programming language
- **Module**: `github.com/OpenSystemsLab/mcp-cli`

## Core Dependencies
- **Cobra**: CLI framework for command structure and argument parsing
- **Bubble Tea**: TUI framework following The Elm Architecture (Model-View-Update)
- **Lip Gloss**: Terminal styling and layout library
- **Bubbles**: Ready-to-use TUI components (list, textinput, viewport)
- **MCP Go SDK**: Official Model Context Protocol implementation

## Architecture Pattern
- **The Elm Architecture**: Model-View-Update pattern via Bubble Tea
- **Single binary**: All functionality contained in `main.go`
- **State-driven UI**: `AppModel` struct as single source of truth

## Build System

### Building
```bash
go build
```
Creates `mcp-cli` executable in project root.

### Dependencies
```bash
go mod tidy
```
Manages and cleans up module dependencies.

### Development
```bash
# Enable verbose logging for debugging
./mcp-cli -v <command>
# Creates debug.log file with detailed TUI behavior
```

## Common Commands

### Testing Different Transports
```bash
# stdio transport
./mcp-cli stdio -e "API_KEY=value" "python server.py"

# SSE transport  
./mcp-cli sse -H "Authorization: Bearer token" http://localhost:8080/mcp

# HTTP transport
./mcp-cli http -H "Authorization: Bearer token" http://localhost:8080/mcp
```

### Debugging
- Use `-v` flag for verbose logging to `debug.log`
- Debug panel shows real-time logs, tool calls, and results
- Tab key switches focus between main panel and debug panel
# timer-slack-viewer

View timer slack values for running Linux processes.

## Usage

```
./timer-slack-viewer              # Show all processes
./timer-slack-viewer -u root      # Filter by user
./timer-slack-viewer -n ssh       # Filter by process name
./timer-slack-viewer -s slack     # Sort by timer slack (largest first)
./timer-slack-viewer -s name      # Sort by process name
./timer-slack-viewer 1234         # Show specific PID
./timer-slack-viewer -j           # JSON output
./timer-slack-viewer --no-header  # Table without header
```

## Options

| Flag | Description |
|------|-------------|
| `-u, --user` | Filter by username (partial match) |
| `-n, --name` | Filter by process name (partial match) |
| `-s, --sort` | Sort by: `pid` (default), `slack`, `name` |
| `-j, --json` | Output as JSON |
| `--no-header` | Suppress table header row |
| `pid_filter` | Show only the specified PID |

## Requirements

- Linux (reads from `/proc`)
- Python 3.6+
- Root access to see all processes (otherwise only your own processes are visible)

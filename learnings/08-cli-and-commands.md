# CLI & Commands

## ELI5

The CLI (Command Line Interface) is how you **control** OpenClaw from the terminal. It's like a remote control with buttons for everything: starting the Gateway, sending messages, checking status, and more.

## Basic Usage

```bash
# The main command
openclaw <command> [options]

# Examples
openclaw gateway              # Start the Gateway
openclaw agent --message "hi" # Send a message to the AI
openclaw status               # Check status
openclaw help                 # Get help
```

## Command Categories

```
┌─────────────────────────────────────────────────────────────┐
│                    CLI COMMANDS                             │
│                                                             │
│  GATEWAY                    AGENT                           │
│  ├── gateway               ├── agent                        │
│  ├── gateway run           ├── agent --message              │
│  └── gateway stop          └── agent --mode rpc             │
│                                                             │
│  CHANNELS                   STATUS                          │
│  ├── channels login        ├── status                       │
│  ├── channels logout       ├── status --all                 │
│  ├── channels status       └── status --deep                │
│  └── channels list                                          │
│                                                             │
│  MESSAGES                   CONFIG                          │
│  ├── message send          ├── config get                   │
│  └── message receive       ├── config set                   │
│                            └── config edit                  │
│                                                             │
│  SETUP                      UTILITIES                       │
│  ├── onboard               ├── doctor                       │
│  ├── pairing approve       ├── update                       │
│  └── pairing list          └── help                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## Key Commands

### Gateway Commands

```bash
# Start the Gateway
openclaw gateway
openclaw gateway --port 18789 --verbose

# Start in background (daemon)
openclaw gateway --daemon

# Stop the Gateway
openclaw gateway stop

# Force restart (kill existing)
openclaw gateway --force
```

### Agent Commands

```bash
# Send a single message
openclaw agent --message "What's the weather?"

# Interactive mode
openclaw agent

# With specific model
openclaw agent --model anthropic/claude-sonnet-4

# With thinking level
openclaw agent --thinking high

# RPC mode (for programmatic use)
openclaw agent --mode rpc --json
```

### Channel Commands

```bash
# Log into WhatsApp (shows QR code)
openclaw channels login

# Check channel status
openclaw channels status

# Detailed status with probing
openclaw channels status --probe

# List all channels
openclaw channels list
```

### Status Commands

```bash
# Quick status
openclaw status

# Detailed status
openclaw status --all

# Probe connections
openclaw status --deep

# Output as JSON
openclaw status --json
```

### Message Commands

```bash
# Send a message to someone
openclaw message send --to "+1234567890" --message "Hello!"

# Send to a specific channel
openclaw message send --channel telegram --to "123456789" --message "Hi!"
```

### Setup Commands

```bash
# Run the setup wizard
openclaw onboard

# Install the daemon
openclaw onboard --install-daemon

# Approve a pairing request
openclaw pairing approve telegram ABC123

# List pairing requests
openclaw pairing list
```

### Config Commands

```bash
# Get a config value
openclaw config get agent.model

# Set a config value
openclaw config set agent.model anthropic/claude-opus-4-5

# Edit config in editor
openclaw config edit
```

### Utility Commands

```bash
# Run diagnostics
openclaw doctor

# Update OpenClaw
openclaw update

# Update to specific channel
openclaw update --channel beta

# Get help
openclaw help
openclaw help gateway
```

## Code Structure

CLI code lives in `src/cli/` and `src/commands/`:

```
src/
├── cli/
│   ├── run-main.js         # Entry point
│   ├── program.ts          # Commander.js setup
│   ├── options.ts          # Common CLI options
│   ├── progress.ts         # Progress indicators
│   └── ...
│
├── commands/
│   ├── gateway/
│   │   ├── index.ts        # Gateway command
│   │   ├── start.ts        # Start logic
│   │   └── stop.ts         # Stop logic
│   ├── agent/
│   │   ├── index.ts        # Agent command
│   │   └── run.ts          # Agent run logic
│   ├── channels/
│   │   ├── index.ts        # Channels command
│   │   ├── login.ts        # Login logic
│   │   └── status.ts       # Status logic
│   ├── message/
│   │   └── send.ts         # Message send
│   ├── status/
│   │   └── index.ts        # Status command
│   ├── config/
│   │   └── index.ts        # Config commands
│   ├── onboard/
│   │   └── index.ts        # Onboarding wizard
│   └── ...
```

## How the CLI Works

```
┌────────────────────────────────────────────────────────────┐
│                     CLI FLOW                               │
│                                                            │
│   $ openclaw agent --message "hi"                         │
│                     │                                      │
│                     ▼                                      │
│   ┌─────────────────────────────────┐                     │
│   │  Parse command with Commander   │                     │
│   │  (src/cli/program.ts)           │                     │
│   └─────────────────┬───────────────┘                     │
│                     │                                      │
│                     ▼                                      │
│   ┌─────────────────────────────────┐                     │
│   │  Load command handler           │                     │
│   │  (src/commands/agent/index.ts)  │                     │
│   └─────────────────┬───────────────┘                     │
│                     │                                      │
│                     ▼                                      │
│   ┌─────────────────────────────────┐                     │
│   │  Connect to Gateway via WS      │                     │
│   │  Send 'agent' request           │                     │
│   └─────────────────┬───────────────┘                     │
│                     │                                      │
│                     ▼                                      │
│   ┌─────────────────────────────────┐                     │
│   │  Stream response to terminal    │                     │
│   │  Display output                 │                     │
│   └─────────────────────────────────┘                     │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

## Creating a Command

Example of a CLI command:

```typescript
// src/commands/mycommand/index.ts
import { Command } from 'commander';
import { createDefaultDeps } from '../../cli/deps.js';

export function registerMyCommand(program: Command) {
  program
    .command('mycommand')
    .description('Does something cool')
    .option('-v, --verbose', 'Verbose output')
    .option('-n, --name <name>', 'A name parameter')
    .action(async (options) => {
      const deps = createDefaultDeps();
      
      if (options.verbose) {
        deps.logger.info('Running in verbose mode');
      }
      
      // Do the thing
      console.log(`Hello, ${options.name || 'world'}!`);
    });
}
```

Register it in the program:

```typescript
// src/cli/program.ts
import { registerMyCommand } from '../commands/mycommand/index.js';

export function createProgram() {
  const program = new Command();
  
  // ... other commands ...
  
  registerMyCommand(program);
  
  return program;
}
```

## Common Options

Options shared across commands:

```typescript
// src/cli/options.ts

// Gateway connection
.option('--port <port>', 'Gateway port', '18789')
.option('--host <host>', 'Gateway host', '127.0.0.1')
.option('--token <token>', 'Auth token')

// Output format
.option('--json', 'Output as JSON')
.option('--verbose', 'Verbose output')
.option('--quiet', 'Minimal output')

// Agent options
.option('--model <model>', 'AI model to use')
.option('--thinking <level>', 'Thinking level')
```

## Progress Indicators

OpenClaw uses styled progress indicators:

```typescript
import { spinner, note, outro } from '@clack/prompts';
import { createProgress } from '../cli/progress.js';

// Spinner for async operations
const s = spinner();
s.start('Connecting to Gateway...');
// ... do work ...
s.stop('Connected!');

// Progress bar
const progress = createProgress({ total: 100 });
for (let i = 0; i <= 100; i++) {
  progress.update(i);
  await sleep(50);
}
progress.stop();
```

## Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | General error |
| 2 | Invalid usage |
| 3 | Gateway not running |
| 4 | Authentication failed |

## Environment Variables

```bash
# Gateway connection
OPENCLAW_GATEWAY_HOST=127.0.0.1
OPENCLAW_GATEWAY_PORT=18789
OPENCLAW_GATEWAY_TOKEN=my-secret-token

# Config file location
OPENCLAW_CONFIG_PATH=~/.openclaw/openclaw.json

# Logging
OPENCLAW_LOG_LEVEL=debug

# Skip channels (for testing)
OPENCLAW_SKIP_CHANNELS=1
```

## TUI Mode

OpenClaw has an interactive terminal UI:

```bash
# Launch TUI
openclaw tui

# Features:
# - Visual chat interface
# - Real-time status
# - Log viewer
# - Session switcher
```

TUI code: `src/tui/`

## Useful Combinations

```bash
# Quick health check
openclaw status && echo "All good!"

# Send message and see response
openclaw agent -m "What time is it?" 2>/dev/null

# Debug mode with full logging
OPENCLAW_LOG_LEVEL=debug openclaw gateway --verbose

# Run in background, check status
openclaw gateway --daemon && sleep 2 && openclaw status
```

## Key Files Recap

| File | Purpose |
|------|---------|
| `openclaw.mjs` | Entry point (shebang script) |
| `src/cli/run-main.js` | CLI bootstrap |
| `src/cli/program.ts` | Commander.js setup |
| `src/commands/*/` | Individual commands |
| `src/cli/progress.ts` | Progress indicators |
| `src/tui/` | Terminal UI |

---

**Next:** [09-code-walkthrough.md](./09-code-walkthrough.md) — Key files and patterns in the codebase.

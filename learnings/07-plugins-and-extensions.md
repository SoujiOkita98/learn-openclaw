# Plugins & Extensions

## ELI5

Plugins are like **add-ons** for OpenClaw. Want to add Microsoft Teams support? There's a plugin for that. Want to add voice calling? Plugin. Want to add a new tool for the AI? Plugin.

They let you extend OpenClaw without changing the core code.

## Types of Extensions

```
┌─────────────────────────────────────────────────────────────┐
│                    EXTENSION TYPES                          │
│                                                             │
│  ┌─────────────────┐  ┌─────────────────┐                  │
│  │    CHANNELS     │  │     TOOLS       │                  │
│  │                 │  │                 │                  │
│  │ • MS Teams      │  │ • Memory/RAG    │                  │
│  │ • Matrix        │  │ • Voice calls   │                  │
│  │ • Zalo          │  │ • Custom tools  │                  │
│  │ • Google Chat   │  │                 │                  │
│  └─────────────────┘  └─────────────────┘                  │
│                                                             │
│  ┌─────────────────┐  ┌─────────────────┐                  │
│  │   SERVICES      │  │    HOOKS        │                  │
│  │                 │  │                 │                  │
│  │ • Background    │  │ • Pre-process   │                  │
│  │   tasks         │  │   messages      │                  │
│  │ • Webhooks      │  │ • Post-process  │                  │
│  │ • Scheduled     │  │   responses     │                  │
│  │   jobs          │  │                 │                  │
│  └─────────────────┘  └─────────────────┘                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## Built-in Extensions

Located in `extensions/`:

| Extension | Type | Description |
|-----------|------|-------------|
| `msteams` | Channel | Microsoft Teams integration |
| `matrix` | Channel | Matrix protocol support |
| `zalo` | Channel | Zalo messenger (group bots) |
| `zalouser` | Channel | Zalo personal accounts |
| `googlechat` | Channel | Google Chat/Workspace |
| `line` | Channel | LINE messenger |
| `bluebubbles` | Channel | iMessage via BlueBubbles |
| `voice-call` | Tool | Phone call capabilities |
| `memory-lancedb` | Tool | Vector memory/RAG |
| `open-prose` | Skill | Agent skill system |
| `copilot-proxy` | Service | GitHub Copilot proxy |
| `nostr` | Channel | Nostr protocol |
| `twitch` | Channel | Twitch chat |
| `tlon` | Channel | Tlon/Urbit |

## Extension Structure

Every extension has this structure:

```
extensions/msteams/
├── openclaw.plugin.json    # Plugin manifest (required)
├── package.json            # NPM dependencies
├── tsconfig.json           # TypeScript config
├── index.ts                # Main entry point (required)
├── src/
│   ├── channel.ts          # Channel implementation
│   └── ...
└── README.md               # Documentation
```

### The Plugin Manifest

`openclaw.plugin.json`:

```json
{
  "id": "msteams",
  "name": "Microsoft Teams",
  "version": "1.0.0",
  "description": "Microsoft Teams channel integration",
  "author": "OpenClaw",
  "main": "index.ts",
  
  "capabilities": {
    "channel": true,           // Is this a channel?
    "tools": [],               // Custom tools provided
    "services": [],            // Background services
    "hooks": []                // Message hooks
  },
  
  "config": {
    "schema": {
      "type": "object",
      "properties": {
        "appId": { "type": "string" },
        "appPassword": { "type": "string" }
      },
      "required": ["appId", "appPassword"]
    }
  }
}
```

### The Entry Point

`index.ts`:

```typescript
import { Plugin, PluginContext } from 'openclaw/plugin-sdk';

export default class MsTeamsPlugin implements Plugin {
  id = 'msteams';
  name = 'Microsoft Teams';
  
  async initialize(ctx: PluginContext): Promise<void> {
    // Set up the plugin
    ctx.logger.info('MS Teams plugin initializing...');
  }
  
  async start(): Promise<void> {
    // Start the channel
  }
  
  async stop(): Promise<void> {
    // Clean up
  }
  
  // Channel interface methods...
  async send(params: SendParams): Promise<void> {
    // Send a message to Teams
  }
}
```

## Plugin SDK

OpenClaw provides a plugin SDK at `openclaw/plugin-sdk`:

```typescript
import { 
  Plugin,
  PluginContext,
  ChannelPlugin,
  ToolPlugin,
  HookPlugin 
} from 'openclaw/plugin-sdk';

// Types and interfaces
interface PluginContext {
  logger: Logger;           // Logging
  config: PluginConfig;     // Plugin configuration
  gateway: GatewayClient;   // Gateway access
  storage: Storage;         // Persistent storage
}
```

## Creating a New Plugin

### Step 1: Create the Directory

```bash
mkdir -p extensions/myplugin
cd extensions/myplugin
```

### Step 2: Create package.json

```json
{
  "name": "@openclaw/plugin-myplugin",
  "version": "1.0.0",
  "type": "module",
  "main": "index.ts",
  "dependencies": {
    "some-api-client": "^1.0.0"
  },
  "devDependencies": {
    "openclaw": "workspace:*"
  },
  "peerDependencies": {
    "openclaw": "*"
  }
}
```

### Step 3: Create the Manifest

```json
{
  "id": "myplugin",
  "name": "My Plugin",
  "version": "1.0.0",
  "description": "Does something cool",
  "main": "index.ts",
  "capabilities": {
    "channel": false,
    "tools": ["my_cool_tool"]
  }
}
```

### Step 4: Implement the Plugin

```typescript
// index.ts
import { Plugin, PluginContext, ToolDefinition } from 'openclaw/plugin-sdk';

export default class MyPlugin implements Plugin {
  id = 'myplugin';
  name = 'My Plugin';
  
  private ctx!: PluginContext;
  
  async initialize(ctx: PluginContext): Promise<void> {
    this.ctx = ctx;
    
    // Register a custom tool
    ctx.registerTool(this.getMyCoolTool());
  }
  
  getMyCoolTool(): ToolDefinition {
    return {
      name: 'my_cool_tool',
      description: 'Does something cool',
      parameters: {
        type: 'object',
        properties: {
          input: { type: 'string', description: 'The input' }
        },
        required: ['input']
      },
      execute: async (params) => {
        // Do the cool thing
        return { result: `Cool result for: ${params.input}` };
      }
    };
  }
  
  async start(): Promise<void> {
    this.ctx.logger.info('My plugin started!');
  }
  
  async stop(): Promise<void> {
    this.ctx.logger.info('My plugin stopped!');
  }
}
```

## Plugin Discovery Order

OpenClaw finds plugins in this order:

1. **Config paths** - Explicitly listed in config
2. **Workspace extensions** - `~/.openclaw/workspace/extensions/`
3. **Global extensions** - `~/.openclaw/extensions/`
4. **Bundled extensions** - `extensions/` in the repo

## Configuring Plugins

In `~/.openclaw/openclaw.json`:

```json5
{
  "plugins": {
    // Enable a bundled plugin
    "msteams": {
      "enabled": true,
      "appId": "your-app-id",
      "appPassword": "your-password"
    },
    
    // Enable a custom plugin
    "myplugin": {
      "enabled": true,
      "path": "/path/to/myplugin"  // Optional custom path
    }
  }
}
```

## Plugin Lifecycle

```
┌────────────────────────────────────────────────────────────┐
│                   PLUGIN LIFECYCLE                         │
│                                                            │
│   1. DISCOVERY                                             │
│      └─► Find all plugins in discovery paths               │
│                                                            │
│   2. LOAD                                                  │
│      └─► Load manifest, validate, import module            │
│                                                            │
│   3. INITIALIZE                                            │
│      └─► Call plugin.initialize(ctx)                       │
│      └─► Register tools, hooks, channels                   │
│                                                            │
│   4. START                                                 │
│      └─► Call plugin.start()                               │
│      └─► Begin handling events                             │
│                                                            │
│   5. RUNNING                                               │
│      └─► Plugin is active, handling requests               │
│                                                            │
│   6. STOP                                                  │
│      └─► Call plugin.stop()                                │
│      └─► Clean up resources                                │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

## Example: Channel Plugin

```typescript
// A minimal channel plugin
import { ChannelPlugin, PluginContext, Message } from 'openclaw/plugin-sdk';

export default class MyChannelPlugin implements ChannelPlugin {
  id = 'mychannel';
  name = 'My Channel';
  isChannel = true;
  
  private client: any;
  private ctx!: PluginContext;
  
  async initialize(ctx: PluginContext): Promise<void> {
    this.ctx = ctx;
    this.client = new MyChannelClient(ctx.config);
  }
  
  async start(): Promise<void> {
    // Listen for messages
    this.client.on('message', (msg: any) => {
      // Normalize and forward to Gateway
      this.ctx.gateway.handleIncomingMessage({
        channel: this.id,
        sessionKey: `${this.id}/${msg.from}/main`,
        sender: { id: msg.from, name: msg.fromName },
        content: { text: msg.text }
      });
    });
    
    await this.client.connect();
  }
  
  async send(params: { sessionKey: string; text: string }): Promise<void> {
    const [_, recipient] = params.sessionKey.split('/');
    await this.client.sendMessage(recipient, params.text);
  }
  
  async stop(): Promise<void> {
    await this.client.disconnect();
  }
  
  getStatus() {
    return {
      connected: this.client.isConnected(),
      uptime: this.client.uptime
    };
  }
}
```

## Example: Tool Plugin

```typescript
// A plugin that adds a custom tool
import { Plugin, PluginContext, ToolDefinition } from 'openclaw/plugin-sdk';

export default class WeatherPlugin implements Plugin {
  id = 'weather';
  name = 'Weather Tool';
  
  async initialize(ctx: PluginContext): Promise<void> {
    ctx.registerTool({
      name: 'get_weather',
      description: 'Get current weather for a location',
      parameters: {
        type: 'object',
        properties: {
          location: { 
            type: 'string', 
            description: 'City name or ZIP code' 
          }
        },
        required: ['location']
      },
      execute: async (params) => {
        const weather = await fetchWeather(params.location);
        return {
          temperature: weather.temp,
          conditions: weather.conditions,
          humidity: weather.humidity
        };
      }
    });
  }
  
  async start(): Promise<void> {}
  async stop(): Promise<void> {}
}
```

## Key Files

Plugin system code:

```
src/plugins/
├── loader.ts           # Plugin discovery and loading
├── registry.ts         # Plugin registry
├── sdk/               # Plugin SDK types
│   └── index.ts
└── ...

dist/plugin-sdk/        # Published SDK (for external plugins)
└── index.js
```

## Key Concepts Recap

| Concept | Description |
|---------|-------------|
| **Plugin** | An extension that adds functionality |
| **Manifest** | `openclaw.plugin.json` describing the plugin |
| **Plugin SDK** | Types and utilities for building plugins |
| **Channel Plugin** | Adds a new messaging platform |
| **Tool Plugin** | Adds new capabilities for the AI |

---

**Next:** [08-cli-and-commands.md](./08-cli-and-commands.md) — The command-line interface.

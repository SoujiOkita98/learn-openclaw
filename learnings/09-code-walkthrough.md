# Code Walkthrough

## ELI5

Let's take a tour of the most important files in the codebase. Think of this as a **map** of where things live and what they do.

## The Entry Point

When you run `openclaw`, here's what happens:

```
$ openclaw agent --message "Hello"
        │
        ▼
┌─────────────────────────────────────┐
│  openclaw.mjs                       │  ← Shebang script
│  #!/usr/bin/env node                │
│  import './dist/cli/run-main.js'    │
└─────────────────┬───────────────────┘
                  │
                  ▼
┌─────────────────────────────────────┐
│  dist/cli/run-main.js               │  ← Bootstrap
│  Loads the CLI program              │
└─────────────────┬───────────────────┘
                  │
                  ▼
┌─────────────────────────────────────┐
│  src/cli/program.ts                 │  ← Command parser
│  Sets up Commander.js               │
│  Registers all commands             │
└─────────────────┬───────────────────┘
                  │
                  ▼
┌─────────────────────────────────────┐
│  src/commands/agent/index.ts        │  ← Command handler
│  Handles the "agent" command        │
└─────────────────────────────────────┘
```

## Core Files

### Configuration

```
src/config/
├── config.ts           # Main config loader
├── schema.ts           # TypeBox schema for config
├── defaults.ts         # Default values
└── migrate.ts          # Config migrations
```

**Key file:** `src/config/config.ts`

```typescript
// Simplified config loading
export async function loadConfig(): Promise<Config> {
  // 1. Find config file
  const configPath = findConfigPath();
  
  // 2. Read and parse
  const raw = await readFile(configPath, 'utf-8');
  const parsed = JSON5.parse(raw);
  
  // 3. Validate against schema
  const validated = validateConfig(parsed);
  
  // 4. Apply defaults
  const config = applyDefaults(validated);
  
  return config;
}
```

### Gateway

```
src/gateway/
├── server.impl.ts      # Main server implementation
├── protocol/
│   ├── schema.ts       # Protocol type definitions
│   ├── methods.ts      # RPC method handlers
│   └── events.ts       # Event definitions
├── handlers/
│   ├── agent.ts        # Agent request handler
│   ├── send.ts         # Send message handler
│   └── ...
├── session/
│   ├── manager.ts      # Session management
│   └── store.ts        # Session storage
└── health.ts           # Health monitoring
```

**Key file:** `src/gateway/server.impl.ts`

```typescript
// Simplified Gateway server
export async function startGatewayServer(options: GatewayOptions) {
  const config = await loadConfig();
  
  // Create WebSocket server
  const wss = new WebSocketServer({ 
    port: config.gateway.port,
    host: config.gateway.bind === 'loopback' ? '127.0.0.1' : '0.0.0.0'
  });
  
  // Initialize channels
  const channels = await initializeChannels(config);
  
  // Initialize plugins
  const plugins = await loadPlugins(config);
  
  // Handle connections
  wss.on('connection', (ws, req) => {
    handleConnection(ws, req, { config, channels, plugins });
  });
  
  // Start channels
  for (const channel of channels) {
    await channel.start();
    channel.on('message', (msg) => routeToAgent(msg));
  }
  
  return { wss, channels, plugins };
}
```

### Agent

```
src/agents/
├── pi-embedded-runner/
│   ├── run.ts          # Main agent runner
│   ├── tools/          # Tool implementations
│   │   ├── bash.ts
│   │   ├── read.ts
│   │   ├── write.ts
│   │   └── ...
│   ├── providers/      # AI provider adapters
│   └── session/        # Session handling
├── system-prompt/
│   ├── builder.ts      # System prompt construction
│   └── templates/      # Prompt templates
└── workspace/
    └── manager.ts      # Workspace management
```

**Key file:** `src/agents/pi-embedded-runner/run.ts`

```typescript
// Simplified agent runner
export async function runAgent(params: AgentRunParams) {
  const { sessionKey, message, config } = params;
  
  // 1. Load or create session
  const session = await sessionManager.getOrCreate(sessionKey);
  
  // 2. Build system prompt
  const systemPrompt = await buildSystemPrompt({
    config,
    session,
    skills: await loadSkills(config)
  });
  
  // 3. Prepare messages
  const messages = [
    ...session.history,
    { role: 'user', content: message }
  ];
  
  // 4. Create AI client
  const ai = createAIClient(config.agent.model);
  
  // 5. Run agent loop
  let response = await ai.chat({
    systemPrompt,
    messages,
    tools: getAvailableTools(config, session)
  });
  
  // 6. Handle tool calls
  while (response.toolCalls?.length > 0) {
    for (const call of response.toolCalls) {
      const result = await executeToolCall(call, session);
      messages.push({ role: 'tool', toolCallId: call.id, content: result });
    }
    response = await ai.chat({ messages });
  }
  
  // 7. Save session
  session.history.push(
    { role: 'user', content: message },
    { role: 'assistant', content: response.text }
  );
  await sessionManager.save(session);
  
  return response.text;
}
```

### Channels

```
src/channels/
├── plugins/
│   ├── index.ts        # Plugin interface
│   ├── load.ts         # Plugin loader
│   ├── normalize/      # Message normalization
│   └── outbound/       # Message sending
├── registry.ts         # Channel registry
└── session.ts          # Session key utilities

src/whatsapp/           # WhatsApp-specific
src/telegram/           # Telegram-specific
src/discord/            # Discord-specific
src/slack/              # Slack-specific
src/signal/             # Signal-specific
src/imessage/           # iMessage-specific
```

**Key file:** `src/channels/plugins/index.ts`

```typescript
// Channel plugin interface
export interface ChannelPlugin {
  id: string;
  name: string;
  
  // Lifecycle
  initialize(ctx: ChannelContext): Promise<void>;
  start(): Promise<void>;
  stop(): Promise<void>;
  
  // Messaging
  send(params: SendParams): Promise<void>;
  
  // Status
  getStatus(): ChannelStatus;
  
  // Events
  on(event: 'message', handler: (msg: NormalizedMessage) => void): void;
}
```

### CLI

```
src/cli/
├── run-main.js         # Entry bootstrap
├── program.ts          # Commander.js setup
├── options.ts          # Shared options
├── deps.ts             # Dependency injection
├── progress.ts         # Progress indicators
└── output.ts           # Output formatting

src/commands/
├── gateway/            # Gateway commands
├── agent/              # Agent commands
├── channels/           # Channel commands
├── message/            # Message commands
├── status/             # Status commands
├── config/             # Config commands
├── onboard/            # Onboarding wizard
└── ...
```

**Key file:** `src/cli/program.ts`

```typescript
// Simplified CLI setup
export function createProgram(): Command {
  const program = new Command();
  
  program
    .name('openclaw')
    .description('Personal AI Assistant')
    .version(packageJson.version);
  
  // Register commands
  registerGatewayCommand(program);
  registerAgentCommand(program);
  registerChannelsCommand(program);
  registerMessageCommand(program);
  registerStatusCommand(program);
  registerConfigCommand(program);
  registerOnboardCommand(program);
  // ... more commands
  
  return program;
}
```

## Common Patterns

### Dependency Injection

Commands use dependency injection for testability:

```typescript
// src/cli/deps.ts
export interface Deps {
  logger: Logger;
  config: Config;
  gatewayClient: GatewayClient;
}

export function createDefaultDeps(): Deps {
  return {
    logger: createLogger(),
    config: loadConfigSync(),
    gatewayClient: new GatewayClient()
  };
}

// In commands
export async function runAgentCommand(
  options: AgentOptions,
  deps: Deps = createDefaultDeps()
) {
  const { logger, gatewayClient } = deps;
  // ... use deps
}
```

### TypeBox Schemas

Type-safe schemas used throughout:

```typescript
// src/config/schema.ts
import { Type, Static } from '@sinclair/typebox';

export const GatewayConfigSchema = Type.Object({
  port: Type.Number({ default: 18789 }),
  bind: Type.Union([
    Type.Literal('loopback'),
    Type.Literal('all')
  ], { default: 'loopback' }),
  mode: Type.Union([
    Type.Literal('local'),
    Type.Literal('remote')
  ], { default: 'local' })
});

// TypeScript type derived from schema
export type GatewayConfig = Static<typeof GatewayConfigSchema>;
```

### Event Emitters

Used for async communication:

```typescript
// Channel emits events
class WhatsAppChannel extends EventEmitter {
  async start() {
    this.client.on('messages.upsert', (msg) => {
      const normalized = normalizeWhatsAppMessage(msg);
      this.emit('message', normalized);
    });
  }
}

// Gateway listens
channel.on('message', async (msg) => {
  await routeToAgent(msg);
});
```

### Streaming Responses

Agent responses stream to clients:

```typescript
// Agent streams output
for await (const chunk of ai.streamChat(params)) {
  if (chunk.type === 'text-delta') {
    yield { type: 'delta', text: chunk.text };
  }
  if (chunk.type === 'tool-call') {
    yield { type: 'tool', call: chunk };
  }
}

// Gateway forwards to WebSocket
for await (const event of agentStream) {
  ws.send(JSON.stringify({
    type: 'event',
    event: 'agent',
    payload: event
  }));
}
```

## Key Utility Files

### Logging

```typescript
// src/logging/logger.ts
import { Logger } from 'tslog';

export function createLogger(name: string): Logger {
  return new Logger({
    name,
    minLevel: process.env.OPENCLAW_LOG_LEVEL || 'info'
  });
}
```

### Error Handling

```typescript
// src/infra/errors.ts
export class OpenClawError extends Error {
  constructor(
    message: string,
    public code: string,
    public details?: Record<string, unknown>
  ) {
    super(message);
    this.name = 'OpenClawError';
  }
}

export class GatewayNotRunningError extends OpenClawError {
  constructor() {
    super('Gateway is not running', 'GATEWAY_NOT_RUNNING');
  }
}
```

### Process Management

```typescript
// src/process/exec.ts
export async function exec(
  command: string,
  options?: ExecOptions
): Promise<ExecResult> {
  return new Promise((resolve, reject) => {
    const proc = spawn(command, {
      shell: true,
      cwd: options?.cwd,
      timeout: options?.timeout
    });
    
    let stdout = '';
    let stderr = '';
    
    proc.stdout.on('data', (data) => stdout += data);
    proc.stderr.on('data', (data) => stderr += data);
    
    proc.on('close', (code) => {
      resolve({ code, stdout, stderr });
    });
  });
}
```

## Testing Patterns

### Unit Tests

Tests are colocated with source files:

```
src/channels/registry.ts
src/channels/registry.test.ts  ← Test file
```

```typescript
// registry.test.ts
import { describe, it, expect } from 'vitest';
import { ChannelRegistry } from './registry.js';

describe('ChannelRegistry', () => {
  it('registers a channel', () => {
    const registry = new ChannelRegistry();
    const channel = createMockChannel('test');
    
    registry.register(channel);
    
    expect(registry.get('test')).toBe(channel);
  });
});
```

### Mocking

```typescript
// Create mock dependencies
const mockDeps = {
  logger: { info: vi.fn(), error: vi.fn() },
  gatewayClient: {
    connect: vi.fn().mockResolvedValue(undefined),
    send: vi.fn().mockResolvedValue({ ok: true })
  }
};

// Use in test
await runAgentCommand({ message: 'test' }, mockDeps);
expect(mockDeps.gatewayClient.send).toHaveBeenCalled();
```

## Build Output

After `pnpm build`:

```
dist/
├── index.js            # Main exports
├── cli/               # CLI code
├── gateway/           # Gateway code
├── agents/            # Agent code
├── channels/          # Channel code
├── commands/          # Command code
├── config/            # Config code
├── plugins/           # Plugin code
├── plugin-sdk/        # SDK for plugins
├── protocol.schema.json  # JSON Schema
└── ...
```

## Quick Reference

| Want to... | Look in... |
|-----------|-----------|
| Add a CLI command | `src/commands/` |
| Modify Gateway behavior | `src/gateway/` |
| Change agent logic | `src/agents/` |
| Add a channel | `src/channels/` or `extensions/` |
| Modify config schema | `src/config/schema.ts` |
| Add a tool | `src/agents/pi-embedded-runner/tools/` |
| Change the system prompt | `src/agents/system-prompt/` |

---

**Next:** [10-data-flow.md](./10-data-flow.md) — How messages flow through the entire system.

# The Gateway

## ELI5

The Gateway is like the **receptionist** at a big office building. When someone comes in (a message arrives), the receptionist:

1. Checks who they are
2. Figures out where they need to go
3. Sends them to the right person (the Agent)
4. Makes sure the response gets back to them

## What the Gateway Does

```
┌─────────────────────────────────────────────────────────────┐
│                         GATEWAY                             │
│                    (WebSocket Server)                       │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              CONNECTION MANAGEMENT                   │   │
│  │  • Accept WebSocket connections                      │   │
│  │  • Authenticate clients (token, password, etc.)      │   │
│  │  • Pair new devices                                  │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              CHANNEL MANAGEMENT                      │   │
│  │  • Connect to WhatsApp, Telegram, Slack, etc.       │   │
│  │  • Receive incoming messages                         │   │
│  │  • Send outgoing messages                            │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              SESSION MANAGEMENT                      │   │
│  │  • Track conversations (who's talking to whom)      │   │
│  │  • Store conversation history                        │   │
│  │  • Route messages to correct agent                   │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              EVENT BROADCASTING                      │   │
│  │  • Notify clients of agent responses                │   │
│  │  • Send health/status updates                       │   │
│  │  • Stream agent output in real-time                 │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## Key Files

The Gateway code lives in `src/gateway/`. Here are the important files:

```
src/gateway/
├── server.impl.ts      # Main server implementation
├── protocol/           # WebSocket protocol definitions
│   ├── schema.ts       # TypeBox schemas for messages
│   ├── methods.ts      # Available RPC methods
│   └── events.ts       # Event types
├── handlers/           # Request handlers
├── session/            # Session management
└── ...
```

## The WebSocket Protocol

The Gateway speaks a simple JSON protocol over WebSocket:

### Connection Flow

```
Client                              Gateway
   │                                   │
   │──── WebSocket Connect ──────────►│
   │                                   │
   │◄──── Connection Accepted ─────────│
   │                                   │
   │──── {type:"req", method:"connect", │
   │      params:{auth:{token:"..."}}} ─►│
   │                                   │
   │◄──── {type:"res", ok:true,        │
   │       payload:{health:...,        │
   │                presence:...}} ─────│
   │                                   │
   │        ✅ Connected!              │
```

### Message Types

**1. Requests (client → server)**
```json
{
  "type": "req",
  "id": "unique-id-123",
  "method": "agent",
  "params": {
    "message": "Hello!",
    "sessionKey": "whatsapp/+1234567890/main"
  }
}
```

**2. Responses (server → client)**
```json
{
  "type": "res",
  "id": "unique-id-123",
  "ok": true,
  "payload": {
    "runId": "run_abc",
    "status": "accepted"
  }
}
```

**3. Events (server → client, unsolicited)**
```json
{
  "type": "event",
  "event": "agent",
  "payload": {
    "runId": "run_abc",
    "delta": "The weather is...",
    "complete": false
  }
}
```

## Available Methods

Here are the main RPC methods the Gateway supports:

| Method | What It Does |
|--------|-------------|
| `connect` | Authenticate and join the Gateway |
| `agent` | Send a message to the AI agent |
| `send` | Send a message to a channel |
| `status` | Get current status |
| `health` | Get health info |
| `sessions.list` | List active sessions |
| `sessions.patch` | Update session settings |
| `node.list` | List connected nodes |
| `node.invoke` | Run a command on a node |

## Session Keys

Every conversation has a unique **session key**:

```
{channel}/{account}/{peer}

Examples:
- whatsapp/+1234567890/main          # DM on WhatsApp
- telegram/bot123456/group_789       # Telegram group
- discord/mybot/dm_user456          # Discord DM
- slack/workspace1/channel_general   # Slack channel
```

The session key determines:
- Where to send responses
- What conversation history to load
- What permissions apply

## Security: Pairing and Allowlists

By default, OpenClaw doesn't respond to strangers:

```
Unknown User                        Gateway
    │                                  │
    │──── "Hey bot!" ─────────────────►│
    │                                  │
    │◄──── "Pairing code: ABC123" ─────│
    │       "Reply with /pair ABC123"  │
    │                                  │
    │      ❌ Message not processed    │
```

To allow someone to talk to your bot:
```bash
# Approve a pairing code
openclaw pairing approve telegram ABC123

# Or add them to the allowlist
# In openclaw.json:
{
  "channels": {
    "telegram": {
      "allowFrom": ["+1234567890"]
    }
  }
}
```

## Configuration

The Gateway is configured in `~/.openclaw/openclaw.json`:

```json5
{
  // Gateway settings
  "gateway": {
    "port": 18789,            // WebSocket port
    "bind": "loopback",       // Only local connections
    "mode": "local"           // or "remote"
  },

  // Channel settings
  "channels": {
    "whatsapp": {
      "enabled": true,
      "allowFrom": ["*"]      // Who can message (DMs)
    },
    "telegram": {
      "botToken": "123:ABC...",
      "allowFrom": ["+1234567890"]
    }
  },

  // Agent settings
  "agent": {
    "model": "anthropic/claude-opus-4-5"
  }
}
```

## Starting the Gateway

```bash
# Normal start
openclaw gateway

# With verbose logging
openclaw gateway --verbose

# Specific port
openclaw gateway --port 18789

# Force start (kill existing)
openclaw gateway --force
```

## Health Monitoring

The Gateway tracks its own health:

```json
{
  "status": "healthy",
  "channels": {
    "whatsapp": { "status": "connected", "uptime": 3600 },
    "telegram": { "status": "connected", "uptime": 3600 },
    "discord": { "status": "error", "error": "Token invalid" }
  },
  "agent": { "status": "ready" },
  "nodes": [
    { "id": "macbook", "status": "connected" }
  ]
}
```

Check health:
```bash
openclaw status          # Quick status
openclaw status --all    # Detailed status
openclaw status --deep   # Probe all connections
```

## Code Walkthrough

### Entry Point: `src/gateway/server.impl.ts`

```typescript
// Simplified version of what happens when Gateway starts

export async function startGatewayServer(options: GatewayOptions) {
  // 1. Load configuration
  const config = await loadConfig();
  
  // 2. Create WebSocket server
  const wss = new WebSocketServer({ port: config.gateway.port });
  
  // 3. Set up channels
  const channels = await initializeChannels(config);
  
  // 4. Handle incoming connections
  wss.on('connection', (ws) => {
    handleConnection(ws, config, channels);
  });
  
  // 5. Start listening for channel messages
  for (const channel of channels) {
    channel.on('message', (msg) => {
      routeToAgent(msg);
    });
  }
}
```

### Handling a Request

```typescript
// When a message comes in on the WebSocket

async function handleRequest(ws: WebSocket, request: Request) {
  switch (request.method) {
    case 'agent':
      // Route to the AI agent
      const runId = await startAgentRun(request.params);
      ws.send(JSON.stringify({
        type: 'res',
        id: request.id,
        ok: true,
        payload: { runId, status: 'accepted' }
      }));
      break;
      
    case 'send':
      // Send a message to a channel
      await sendToChannel(request.params);
      break;
      
    // ... more methods
  }
}
```

## Key Concepts Recap

| Concept | Description |
|---------|-------------|
| **Gateway** | The central WebSocket server |
| **Protocol** | JSON messages: req, res, event |
| **Session Key** | Unique ID for each conversation |
| **Pairing** | Security mechanism for new contacts |
| **Health** | Status tracking for all components |

---

**Next:** [04-the-agent.md](./04-the-agent.md) — The AI brain that actually understands and responds.

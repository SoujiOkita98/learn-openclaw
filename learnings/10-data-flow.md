# Data Flow

## ELI5

Let's trace the complete journey of a message through OpenClaw — from when you send "What's the weather?" on WhatsApp to when you see the response.

## The Complete Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│                     COMPLETE MESSAGE FLOW                           │
│                                                                     │
│  1. USER SENDS MESSAGE                                              │
│     ┌─────────────┐                                                 │
│     │  WhatsApp   │ "What's the weather?"                          │
│     │  (on phone) │                                                 │
│     └──────┬──────┘                                                 │
│            │                                                        │
│            ▼                                                        │
│  2. WHATSAPP SERVERS                                                │
│     ┌─────────────┐                                                 │
│     │  WhatsApp   │ Delivers to linked devices                     │
│     │   Cloud     │                                                 │
│     └──────┬──────┘                                                 │
│            │                                                        │
│            ▼                                                        │
│  3. BAILEYS RECEIVES                                                │
│     ┌─────────────┐                                                 │
│     │  Baileys    │ OpenClaw's WhatsApp connection                 │
│     │  (in Node)  │ Receives encrypted message, decrypts it        │
│     └──────┬──────┘                                                 │
│            │                                                        │
│            ▼                                                        │
│  4. CHANNEL NORMALIZES                                              │
│     ┌─────────────────────────────────────────────────────────┐    │
│     │  src/channels/plugins/normalize/whatsapp.ts             │    │
│     │                                                         │    │
│     │  Input (WhatsApp format):                              │    │
│     │  { key: { remoteJid: '1234@s.whatsapp.net' },          │    │
│     │    message: { conversation: "What's the weather?" } }  │    │
│     │                                                         │    │
│     │  Output (normalized):                                   │    │
│     │  { channel: 'whatsapp',                                 │    │
│     │    sessionKey: 'whatsapp/+1234567890/main',            │    │
│     │    sender: { id: '+1234567890', name: 'John' },        │    │
│     │    content: { text: "What's the weather?" } }          │    │
│     └──────────────────────────┬──────────────────────────────┘    │
│                                │                                    │
│                                ▼                                    │
│  5. GATEWAY RECEIVES                                                │
│     ┌─────────────────────────────────────────────────────────┐    │
│     │  src/gateway/server.impl.ts                             │    │
│     │                                                         │    │
│     │  - Check allowlist: Is sender allowed?                  │    │
│     │  - Check pairing: Is sender paired?                     │    │
│     │  - Find/create session: Load conversation history       │    │
│     └──────────────────────────┬──────────────────────────────┘    │
│                                │                                    │
│                                ▼                                    │
│  6. ROUTE TO AGENT                                                  │
│     ┌─────────────────────────────────────────────────────────┐    │
│     │  src/routing/router.ts                                  │    │
│     │                                                         │    │
│     │  - Determine which agent handles this session           │    │
│     │  - Queue message if agent is busy                       │    │
│     │  - Start agent run                                      │    │
│     └──────────────────────────┬──────────────────────────────┘    │
│                                │                                    │
│                                ▼                                    │
│  7. AGENT PROCESSES                                                 │
│     ┌─────────────────────────────────────────────────────────┐    │
│     │  src/agents/pi-embedded-runner/run.ts                   │    │
│     │                                                         │    │
│     │  a. Load session history (past messages)                │    │
│     │  b. Build system prompt (who the AI is, what it can do) │    │
│     │  c. Send to AI model (Claude/GPT)                       │    │
│     └──────────────────────────┬──────────────────────────────┘    │
│                                │                                    │
│                                ▼                                    │
│  8. AI DECIDES                                                      │
│     ┌─────────────────────────────────────────────────────────┐    │
│     │  Anthropic/OpenAI API                                   │    │
│     │                                                         │    │
│     │  AI thinks: "User wants weather. I should use the      │    │
│     │  browser tool to check a weather website."              │    │
│     │                                                         │    │
│     │  Returns: { toolCalls: [{ name: 'browser',             │    │
│     │                          params: {...} }] }             │    │
│     └──────────────────────────┬──────────────────────────────┘    │
│                                │                                    │
│                                ▼                                    │
│  9. TOOL EXECUTES                                                   │
│     ┌─────────────────────────────────────────────────────────┐    │
│     │  src/agents/pi-embedded-runner/tools/browser.ts         │    │
│     │                                                         │    │
│     │  - Open browser to weather.com                          │    │
│     │  - Navigate to user's location                          │    │
│     │  - Extract weather data                                 │    │
│     │  - Return: "72°F, Sunny, SF"                           │    │
│     └──────────────────────────┬──────────────────────────────┘    │
│                                │                                    │
│                                ▼                                    │
│  10. AI CRAFTS RESPONSE                                             │
│     ┌─────────────────────────────────────────────────────────┐    │
│     │  Anthropic/OpenAI API (second call)                     │    │
│     │                                                         │    │
│     │  AI sees tool result, crafts friendly response:         │    │
│     │  "It's 72°F and sunny in San Francisco! Perfect         │    │
│     │   weather for a walk. 🌞"                               │    │
│     └──────────────────────────┬──────────────────────────────┘    │
│                                │                                    │
│                                ▼                                    │
│  11. SAVE SESSION                                                   │
│     ┌─────────────────────────────────────────────────────────┐    │
│     │  src/agents/pi-embedded-runner/session/                 │    │
│     │                                                         │    │
│     │  - Append user message to history                       │    │
│     │  - Append assistant response to history                 │    │
│     │  - Save to ~/.openclaw/sessions/                        │    │
│     └──────────────────────────┬──────────────────────────────┘    │
│                                │                                    │
│                                ▼                                    │
│  12. GATEWAY SENDS RESPONSE                                         │
│     ┌─────────────────────────────────────────────────────────┐    │
│     │  src/channels/plugins/outbound/whatsapp.ts              │    │
│     │                                                         │    │
│     │  - Format response for WhatsApp                         │    │
│     │  - Handle chunking if message too long                  │    │
│     │  - Send via Baileys                                     │    │
│     └──────────────────────────┬──────────────────────────────┘    │
│                                │                                    │
│                                ▼                                    │
│  13. WHATSAPP DELIVERS                                              │
│     ┌─────────────────────────────────────────────────────────┐    │
│     │  WhatsApp servers → User's phone                        │    │
│     │                                                         │    │
│     │  User sees: "It's 72°F and sunny in San Francisco!     │    │
│     │              Perfect weather for a walk. 🌞"            │    │
│     └─────────────────────────────────────────────────────────┘    │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

## Timing Breakdown

```
Event                          Time (typical)
─────────────────────────────────────────────
User sends message             t=0ms
WhatsApp delivers              t=100-500ms
Baileys receives               t=500-800ms
Gateway processes              t=800-850ms
Agent starts                   t=850-900ms
AI first call                  t=900-2000ms
Tool executes (browser)        t=2000-4000ms
AI second call                 t=4000-5000ms
Response sent                  t=5000-5100ms
User receives                  t=5100-5500ms
─────────────────────────────────────────────
Total                          ~5-6 seconds
```

## Data Formats at Each Step

### 1. Raw WhatsApp Message

```javascript
{
  key: {
    remoteJid: '1234567890@s.whatsapp.net',
    fromMe: false,
    id: 'ABCD1234'
  },
  messageTimestamp: 1705329600,
  pushName: 'John',
  message: {
    conversation: "What's the weather?"
  }
}
```

### 2. Normalized Message

```typescript
{
  channel: 'whatsapp',
  sessionKey: 'whatsapp/+1234567890/main',
  messageId: 'ABCD1234',
  timestamp: 1705329600000,
  sender: {
    id: '+1234567890',
    name: 'John',
    isOwner: false
  },
  content: {
    text: "What's the weather?",
    media: null
  },
  replyTo: null,
  groupInfo: null
}
```

### 3. Agent Input

```typescript
{
  sessionKey: 'whatsapp/+1234567890/main',
  message: "What's the weather?",
  history: [
    { role: 'user', content: 'Hi!' },
    { role: 'assistant', content: 'Hello! How can I help you today?' }
  ],
  config: {
    model: 'anthropic/claude-opus-4-5',
    thinkingLevel: 'medium'
  }
}
```

### 4. AI Request

```json
{
  "model": "claude-opus-4-5-20260115",
  "messages": [
    { "role": "system", "content": "You are OpenClaw..." },
    { "role": "user", "content": "Hi!" },
    { "role": "assistant", "content": "Hello! How can I help?" },
    { "role": "user", "content": "What's the weather?" }
  ],
  "tools": [
    {
      "name": "browser",
      "description": "Control a web browser",
      "input_schema": { ... }
    }
  ]
}
```

### 5. AI Response (with tool call)

```json
{
  "content": [
    {
      "type": "tool_use",
      "id": "tool_123",
      "name": "browser",
      "input": {
        "action": "navigate",
        "url": "https://weather.com/..."
      }
    }
  ],
  "stop_reason": "tool_use"
}
```

### 6. Tool Result

```typescript
{
  toolCallId: 'tool_123',
  result: {
    success: true,
    data: {
      temperature: '72°F',
      conditions: 'Sunny',
      location: 'San Francisco, CA'
    }
  }
}
```

### 7. Final AI Response

```json
{
  "content": [
    {
      "type": "text",
      "text": "It's 72°F and sunny in San Francisco! Perfect weather for a walk. 🌞"
    }
  ],
  "stop_reason": "end_turn"
}
```

### 8. Outbound Message

```typescript
{
  channel: 'whatsapp',
  recipient: '1234567890@s.whatsapp.net',
  text: "It's 72°F and sunny in San Francisco! Perfect weather for a walk. 🌞",
  replyTo: 'ABCD1234'  // Quote the original message
}
```

## WebSocket Events During Flow

The Gateway streams events to connected clients:

```typescript
// 1. Agent accepted
{ type: 'event', event: 'agent', payload: { 
  runId: 'run_xyz', 
  status: 'accepted' 
}}

// 2. Agent thinking
{ type: 'event', event: 'agent', payload: { 
  runId: 'run_xyz', 
  status: 'thinking' 
}}

// 3. Tool call
{ type: 'event', event: 'agent', payload: { 
  runId: 'run_xyz', 
  toolCall: { name: 'browser', id: 'tool_123' }
}}

// 4. Tool result
{ type: 'event', event: 'agent', payload: { 
  runId: 'run_xyz', 
  toolResult: { id: 'tool_123', success: true }
}}

// 5. Text streaming
{ type: 'event', event: 'agent', payload: { 
  runId: 'run_xyz', 
  delta: "It's 72°F" 
}}

{ type: 'event', event: 'agent', payload: { 
  runId: 'run_xyz', 
  delta: " and sunny in San Francisco!" 
}}

// 6. Complete
{ type: 'event', event: 'agent', payload: { 
  runId: 'run_xyz', 
  status: 'complete',
  text: "It's 72°F and sunny in San Francisco! Perfect weather for a walk. 🌞"
}}
```

## Error Flow

What happens when something goes wrong:

```
User: "What's the weather?"
        │
        ▼
┌─────────────────────────────────┐
│ Error at any step               │
│                                 │
│ • Network error                 │
│ • AI rate limited               │
│ • Tool failed                   │
│ • Channel disconnected          │
└────────────┬────────────────────┘
             │
             ▼
┌─────────────────────────────────┐
│ Error handling:                 │
│                                 │
│ 1. Log the error               │
│ 2. Retry if transient          │
│ 3. Send error to user          │
│ 4. Emit error event            │
└────────────┬────────────────────┘
             │
             ▼
┌─────────────────────────────────┐
│ User sees:                      │
│                                 │
│ "Sorry, I encountered an error │
│  while checking the weather.   │
│  Please try again."            │
└─────────────────────────────────┘
```

## Session Storage

Sessions are persisted to disk:

```
~/.openclaw/
├── sessions/
│   ├── whatsapp_+1234567890_main.json
│   ├── telegram_123456789_main.json
│   └── ...
├── credentials/
│   ├── whatsapp/           # WhatsApp auth
│   └── ...
└── config/
    └── openclaw.json       # Configuration
```

Session file format:

```json
{
  "sessionKey": "whatsapp/+1234567890/main",
  "created": "2024-01-15T10:00:00Z",
  "lastActivity": "2024-01-16T15:30:00Z",
  "history": [
    { "role": "user", "content": "Hi!", "timestamp": "..." },
    { "role": "assistant", "content": "Hello!", "timestamp": "..." }
  ],
  "metadata": {
    "model": "anthropic/claude-opus-4-5",
    "thinkingLevel": "medium"
  }
}
```

## Key Takeaways

1. **Messages flow through well-defined stages** — Each component has a clear responsibility
2. **Data is normalized early** — Platform-specific formats become standard OpenClaw messages
3. **The agent loop can iterate** — Tool calls create cycles until the AI is satisfied
4. **Everything streams** — Responses flow back to users in real-time
5. **Sessions persist everything** — Full conversation history is maintained

---

**Congratulations!** You've completed the OpenClaw learning guide. You now understand:

- What OpenClaw is and why it exists
- The architecture and key components
- How the Gateway, Agent, and Channels work
- How to extend OpenClaw with plugins
- The CLI and how to use it
- Key code patterns and files
- How data flows through the system

**Next steps:**
- Try running `openclaw onboard` to set it up
- Read the docs at https://docs.openclaw.ai
- Explore the source code in `src/`
- Build something cool!

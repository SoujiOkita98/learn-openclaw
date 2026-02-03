# The Big Picture

## Architecture Overview

OpenClaw has a **hub-and-spoke** architecture. Everything connects to one central hub called the **Gateway**.

```
                         ┌──────────────┐
                         │   CLOUD AI   │
                         │ (Claude/GPT) │
                         └──────┬───────┘
                                │
                                │ API calls
                                ▼
┌────────────────────────────────────────────────────────────────┐
│                        YOUR MACHINE                            │
│                                                                │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐         │
│  │ WhatsApp │ │ Telegram │ │  Slack   │ │ Discord  │  ...    │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘         │
│       │            │            │            │                 │
│       └────────────┴─────┬──────┴────────────┘                 │
│                          │                                     │
│                          ▼                                     │
│  ┌────────────────────────────────────────────────────────┐   │
│  │                      GATEWAY                           │   │
│  │              (WebSocket Server @ :18789)               │   │
│  │                                                        │   │
│  │  • Receives messages from all channels                 │   │
│  │  • Routes messages to the right agent                  │   │
│  │  • Manages sessions and conversation history           │   │
│  │  • Sends responses back to channels                    │   │
│  └────────────────────────┬───────────────────────────────┘   │
│                           │                                    │
│         ┌─────────────────┼─────────────────┐                 │
│         │                 │                 │                  │
│         ▼                 ▼                 ▼                  │
│  ┌────────────┐   ┌────────────┐   ┌────────────┐            │
│  │   Agent    │   │   Tools    │   │   Nodes    │            │
│  │  (AI Brain)│   │ (Browser,  │   │ (Devices:  │            │
│  │            │   │  Files,    │   │  Mac, iOS, │            │
│  │            │   │  Code...)  │   │  Android)  │            │
│  └────────────┘   └────────────┘   └────────────┘            │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

## The Three Main Parts

### 1. Gateway (The Traffic Controller)

Think of it like an **air traffic control tower**. It:

- Listens for incoming messages from all your messaging apps
- Decides where each message should go
- Keeps track of all conversations
- Makes sure responses get back to the right place

**Technical:** A WebSocket server running on port 18789 by default.

### 2. Agent (The AI Brain)

This is where the thinking happens. It:

- Receives messages from the Gateway
- Uses AI (Claude/GPT) to understand and respond
- Can use "tools" to do real things (browse web, run code, etc.)
- Has a "session" memory for each conversation

**Technical:** Uses the Pi agent runtime with embedded LLM providers.

### 3. Channels (The Messengers)

These are the connections to messaging platforms:

| Channel | How It Connects |
|---------|-----------------|
| WhatsApp | Baileys (web protocol) |
| Telegram | grammY (Bot API) |
| Slack | Bolt (App framework) |
| Discord | discord.js |
| Signal | signal-cli |
| iMessage | imsg (macOS only) |

## Directory Structure

```
openclaw/
│
├── src/                    # 🧠 Core source code (TypeScript)
│   ├── gateway/           # The Gateway server
│   ├── agents/            # AI agent runtime
│   ├── channels/          # Channel integrations
│   ├── cli/               # Command-line interface
│   ├── commands/          # CLI command implementations
│   ├── config/            # Configuration loading
│   ├── plugins/           # Plugin system
│   ├── web/               # Web interfaces
│   ├── browser/           # Browser automation
│   ├── media/             # Image/audio/video handling
│   ├── discord/           # Discord-specific code
│   ├── telegram/          # Telegram-specific code
│   ├── slack/             # Slack-specific code
│   ├── signal/            # Signal-specific code
│   ├── imessage/          # iMessage-specific code
│   └── ...
│
├── apps/                   # 📱 Native applications
│   ├── macos/             # macOS menu bar app (Swift)
│   ├── ios/               # iOS node app (Swift)
│   ├── android/           # Android node app (Kotlin)
│   └── shared/            # Shared Swift code (OpenClawKit)
│
├── extensions/             # 🔌 Plugins
│   ├── msteams/           # Microsoft Teams
│   ├── matrix/            # Matrix protocol
│   ├── zalo/              # Zalo messenger
│   ├── voice-call/        # Phone calls
│   └── ...
│
├── docs/                   # 📚 Documentation (600+ files!)
│   ├── channels/          # Channel setup guides
│   ├── gateway/           # Gateway operations
│   ├── concepts/          # Architecture docs
│   └── ...
│
├── skills/                 # 🎯 Agent skills (markdown)
│
└── ui/                     # 🖥️ Web UI components
```

## How a Message Flows

Let's trace what happens when you send "What's the weather?" on WhatsApp:

```
1. You send "What's the weather?" on WhatsApp
                    │
                    ▼
2. WhatsApp servers receive it
                    │
                    ▼
3. Baileys (in OpenClaw) receives the message
                    │
                    ▼
4. Gateway receives the message
   - Identifies: who sent it, what channel, what session
   - Checks: are they allowed to talk to the bot?
                    │
                    ▼
5. Gateway routes message to Agent
                    │
                    ▼
6. Agent processes the message:
   - Reads conversation history (session)
   - Sends to AI (Claude/GPT)
   - AI decides to use a "weather tool"
   - Tool fetches weather data
   - AI crafts a response
                    │
                    ▼
7. Agent sends response back to Gateway
                    │
                    ▼
8. Gateway sends response via WhatsApp
                    │
                    ▼
9. You see "It's 72°F and sunny in San Francisco!" on WhatsApp
```

## Communication Protocol

Everything talks via **WebSocket** using JSON messages:

```json
// Client sends a request
{
  "type": "req",
  "id": "abc123",
  "method": "agent",
  "params": {
    "message": "What's the weather?"
  }
}

// Server sends a response
{
  "type": "res",
  "id": "abc123",
  "ok": true,
  "payload": {
    "status": "accepted",
    "runId": "run_xyz"
  }
}

// Server sends events (streaming)
{
  "type": "event",
  "event": "agent",
  "payload": {
    "runId": "run_xyz",
    "text": "It's 72°F..."
  }
}
```

## Key Design Principles

### 1. Local-First
Everything runs on your machine. Your data stays with you.

### 2. Single Gateway
One Gateway per machine. It owns all channel connections.

### 3. Extensible
Add new channels, tools, or features via plugins.

### 4. Security by Default
- DMs require pairing (approval) before the bot responds
- Groups have activation modes (mention-only, always, etc.)
- Tool access can be restricted

### 5. Session Isolation
Each conversation has its own session with separate memory and context.

## What's NOT in This Repo

- The AI models themselves (Claude, GPT) — these are API calls
- Your messaging app accounts — you link them during setup
- Your conversation data — stored in `~/.openclaw/`

---

**Next:** [03-the-gateway.md](./03-the-gateway.md) — Deep dive into the Gateway, the heart of OpenClaw.

# Channels

## ELI5

Channels are the **doorways** that let OpenClaw talk to different messaging apps. Each channel is like learning a new language — OpenClaw knows how to speak "WhatsApp", "Telegram", "Slack", and many more.

## Supported Channels

### Core Channels (Built-in)

| Channel | Library Used | How It Connects |
|---------|-------------|-----------------|
| WhatsApp | Baileys | Web protocol (like WhatsApp Web) |
| Telegram | grammY | Bot API (create a bot via @BotFather) |
| Slack | Bolt | Socket Mode (create a Slack app) |
| Discord | discord.js | Bot API (create a Discord bot) |
| Signal | signal-cli | Local daemon |
| iMessage | imsg | macOS only, reads Messages.app |
| WebChat | Built-in | Web interface served by Gateway |

### Extension Channels (Plugins)

| Channel | Location |
|---------|----------|
| Microsoft Teams | `extensions/msteams/` |
| Matrix | `extensions/matrix/` |
| Zalo | `extensions/zalo/` |
| Google Chat | `extensions/googlechat/` |
| Line | Built-in (`src/line/`) |
| BlueBubbles | `extensions/bluebubbles/` |
| Nostr | `extensions/nostr/` |
| Twitch | `extensions/twitch/` |

## How Channels Work

```
┌────────────────────────────────────────────────────────────────┐
│                     CHANNEL ARCHITECTURE                       │
│                                                                │
│  External Service          Channel Adapter          Gateway    │
│  (WhatsApp servers)        (Baileys)               (OpenClaw)  │
│                                                                │
│  ┌──────────────┐      ┌─────────────────┐      ┌──────────┐ │
│  │              │      │                 │      │          │ │
│  │   WhatsApp   │◄────►│  Baileys lib    │◄────►│  Gateway │ │
│  │   servers    │      │  (translates    │      │  routes  │ │
│  │              │      │   messages)     │      │  to agent│ │
│  └──────────────┘      └─────────────────┘      └──────────┘ │
│                                                                │
│  The adapter handles:                                          │
│  - Authentication (login, tokens)                              │
│  - Message format conversion                                   │
│  - Media handling (images, audio, video)                       │
│  - Typing indicators, read receipts                            │
│  - Reconnection and error handling                             │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

## Channel Configuration

Each channel is configured in `~/.openclaw/openclaw.json`:

### WhatsApp

```json5
{
  "channels": {
    "whatsapp": {
      "enabled": true,
      "allowFrom": ["*"],           // Who can DM (use phone numbers)
      "groups": {                   // Group settings
        "*": {                      // All groups
          "requireMention": true    // Must mention bot
        }
      }
    }
  }
}
```

**Setup:** Run `openclaw channels login` and scan the QR code with WhatsApp.

### Telegram

```json5
{
  "channels": {
    "telegram": {
      "botToken": "123456789:ABCdef...",  // From @BotFather
      "allowFrom": ["123456789"],          // Telegram user IDs
      "groups": {
        "*": {
          "requireMention": true
        }
      }
    }
  }
}
```

**Setup:** 
1. Message @BotFather on Telegram
2. Create a bot with `/newbot`
3. Copy the token

### Discord

```json5
{
  "channels": {
    "discord": {
      "token": "your-bot-token",
      "dm": {
        "policy": "pairing",         // Require pairing for DMs
        "allowFrom": ["*"]           // Or specific user IDs
      },
      "guilds": {                    // Server settings
        "123456789": {               // Server ID
          "allowedChannels": ["general", "bot-chat"]
        }
      }
    }
  }
}
```

### Slack

```json5
{
  "channels": {
    "slack": {
      "botToken": "xoxb-...",        // Bot token
      "appToken": "xapp-...",        // App-level token
      "dm": {
        "policy": "pairing"
      }
    }
  }
}
```

## Message Normalization

Different apps have different message formats. OpenClaw normalizes them:

```typescript
// External WhatsApp message
{
  key: { remoteJid: '1234567890@s.whatsapp.net', id: 'ABC123' },
  message: { conversation: 'Hello!' },
  pushName: 'John'
}

// Normalized OpenClaw message
{
  channel: 'whatsapp',
  sessionKey: 'whatsapp/+1234567890/main',
  sender: {
    id: '+1234567890',
    name: 'John'
  },
  content: {
    text: 'Hello!',
    media: null
  },
  timestamp: 1705329600000
}
```

## Key Files

Channel code is spread across several directories:

```
src/
├── channels/               # Shared channel logic
│   ├── plugins/           # Channel plugin system
│   │   ├── index.ts       # Plugin interface
│   │   ├── load.ts        # Plugin loader
│   │   ├── normalize/     # Message normalization
│   │   │   ├── whatsapp.ts
│   │   │   ├── telegram.ts
│   │   │   └── ...
│   │   └── outbound/      # Sending messages
│   │       ├── whatsapp.ts
│   │       ├── telegram.ts
│   │       └── ...
│   ├── registry.ts        # Channel registry
│   ├── allowlist-match.ts # Permission checking
│   └── command-gating.ts  # Chat command handling
│
├── whatsapp/              # WhatsApp-specific
├── telegram/              # Telegram-specific
├── discord/               # Discord-specific
├── slack/                 # Slack-specific
├── signal/                # Signal-specific
├── imessage/              # iMessage-specific
└── web/                   # WebChat
```

## The Channel Plugin Interface

Every channel implements this interface:

```typescript
interface ChannelPlugin {
  // Unique channel identifier
  id: string;  // e.g., 'whatsapp', 'telegram'
  
  // Human-readable name
  name: string;  // e.g., 'WhatsApp', 'Telegram'
  
  // Initialize the channel
  initialize(config: ChannelConfig): Promise<void>;
  
  // Start listening for messages
  start(): Promise<void>;
  
  // Stop the channel
  stop(): Promise<void>;
  
  // Send a message
  send(params: SendParams): Promise<void>;
  
  // Get channel status
  getStatus(): ChannelStatus;
  
  // Event handlers
  on(event: 'message', handler: MessageHandler): void;
  on(event: 'error', handler: ErrorHandler): void;
}
```

## DM Policies: Security

OpenClaw protects you from strangers with DM policies:

### Pairing (Default)

```
Stranger: "Hey bot!"
Bot: "🔐 Pairing required. Code: ABC123
     Ask the owner to run: openclaw pairing approve telegram ABC123"
```

The owner then approves:
```bash
openclaw pairing approve telegram ABC123
```

### Open (Explicit Opt-in)

```json5
{
  "channels": {
    "telegram": {
      "dm": {
        "policy": "open",      // Anyone can message
        "allowFrom": ["*"]     // Really, anyone
      }
    }
  }
}
```

⚠️ **Warning:** Only do this if you know what you're doing!

## Group Settings

Groups have their own rules:

### Activation Modes

| Mode | When Bot Responds |
|------|-------------------|
| `mention` | Only when @mentioned |
| `always` | Every message (careful!) |
| `reply` | When replied to |

```json5
{
  "channels": {
    "telegram": {
      "groups": {
        "123456789": {              // Specific group
          "activation": "mention"
        },
        "*": {                      // All other groups
          "activation": "mention",
          "requireMention": true
        }
      }
    }
  }
}
```

### Chat Commands

Users in allowed groups/DMs can use these commands:

| Command | What It Does |
|---------|-------------|
| `/new` | Reset conversation |
| `/status` | Show bot status |
| `/think high` | Set thinking level |
| `/verbose on` | Detailed responses |
| `/activation mention` | Set group mode |

## Media Handling

Channels handle media (images, audio, video):

```
User sends image on WhatsApp
        │
        ▼
┌─────────────────────┐
│ WhatsApp adapter    │
│ downloads image     │
│ to temp file        │
└─────────────────────┘
        │
        ▼
┌─────────────────────┐
│ Media pipeline      │
│ - Resize if needed  │
│ - Convert formats   │
│ - Extract metadata  │
└─────────────────────┘
        │
        ▼
┌─────────────────────┐
│ Agent receives:     │
│ - Image file path   │
│ - Image description │
│ - Original metadata │
└─────────────────────┘
```

Media handling code: `src/media/`

## Adding a New Channel

To add a new channel as an extension:

1. Create `extensions/mychannel/`
2. Add `openclaw.plugin.json`:
```json
{
  "id": "mychannel",
  "name": "My Channel",
  "version": "1.0.0",
  "channel": true
}
```

3. Add `package.json` with dependencies
4. Implement the channel adapter in `index.ts`

## Status and Monitoring

Check channel status:

```bash
# Quick status
openclaw channels status

# Detailed status with connection probing
openclaw channels status --probe

# Output:
# ┌──────────┬───────────┬────────────────────┐
# │ Channel  │ Status    │ Details            │
# ├──────────┼───────────┼────────────────────┤
# │ whatsapp │ connected │ 2 groups, 5 DMs    │
# │ telegram │ connected │ @mybot             │
# │ discord  │ error     │ Invalid token      │
# └──────────┴───────────┴────────────────────┘
```

## Key Concepts Recap

| Concept | Description |
|---------|-------------|
| **Channel** | A connection to a messaging platform |
| **Adapter** | Code that translates between OpenClaw and the platform |
| **Normalization** | Converting platform-specific messages to standard format |
| **DM Policy** | Rules for who can message the bot directly |
| **Group Activation** | Rules for when the bot responds in groups |

---

**Next:** [06-native-apps.md](./06-native-apps.md) — The macOS, iOS, and Android apps that extend OpenClaw.

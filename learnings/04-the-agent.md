# The Agent

## ELI5

The Agent is the **brain** of OpenClaw. When you send a message, the Agent:

1. **Reads** your message and past conversation
2. **Thinks** about what you want (using AI)
3. **Acts** if needed (run code, browse web, etc.)
4. **Responds** with a helpful answer

It's like having a super-smart assistant who remembers everything you've talked about and can actually *do* things for you.

## The Agent Loop

```
┌────────────────────────────────────────────────────────────┐
│                      AGENT LOOP                            │
│                                                            │
│   ┌──────────┐    ┌──────────┐    ┌──────────┐           │
│   │ RECEIVE  │───►│  THINK   │───►│   ACT    │           │
│   │ message  │    │  (LLM)   │    │ (tools)  │           │
│   └──────────┘    └────┬─────┘    └────┬─────┘           │
│        ▲               │               │                  │
│        │               │               │                  │
│        │               ▼               ▼                  │
│        │         ┌──────────┐    ┌──────────┐            │
│        │         │ RESPOND  │◄───│ OBSERVE  │            │
│        │         │  (text)  │    │ (result) │            │
│        │         └────┬─────┘    └──────────┘            │
│        │              │                                   │
│        └──────────────┘ (loop if more tools needed)      │
│                                                           │
└────────────────────────────────────────────────────────────┘
```

## How the Agent Works

### Step 1: Receive Message

The Gateway sends a message to the Agent:
```json
{
  "sessionKey": "whatsapp/+1234567890/main",
  "message": "What files are in my Downloads folder?",
  "history": [
    {"role": "user", "content": "Hi!"},
    {"role": "assistant", "content": "Hello! How can I help?"}
  ]
}
```

### Step 2: Build the Prompt

The Agent constructs a prompt for the AI:

```
System: You are OpenClaw, a helpful AI assistant. You have access 
to these tools: bash, read_file, write_file, browser...

User's conversation history:
- User: Hi!
- Assistant: Hello! How can I help?

User's new message: What files are in my Downloads folder?
```

### Step 3: AI Thinks

The AI (Claude/GPT) receives the prompt and decides what to do:

```
I need to list the files in the Downloads folder.
I'll use the bash tool to run: ls -la ~/Downloads
```

### Step 4: Execute Tool

The Agent runs the requested tool:

```bash
$ ls -la ~/Downloads
total 24
-rw-r--r--  1 user  staff  1234 Jan 15 10:30 document.pdf
-rw-r--r--  1 user  staff  5678 Jan 14 09:20 image.png
```

### Step 5: Observe & Respond

The AI sees the tool output and crafts a response:

```
You have 2 files in your Downloads folder:
1. document.pdf (1.2 KB) - modified Jan 15
2. image.png (5.5 KB) - modified Jan 14
```

## Tools: What the Agent Can Do

Tools are actions the Agent can take. Here are the main ones:

### Code Execution
| Tool | What It Does |
|------|-------------|
| `bash` | Run shell commands |
| `process` | Start/manage processes |

### File Operations
| Tool | What It Does |
|------|-------------|
| `read` | Read file contents |
| `write` | Write/create files |
| `edit` | Edit existing files |

### Browser
| Tool | What It Does |
|------|-------------|
| `browser` | Control a web browser (navigate, click, type) |

### Device Control (via Nodes)
| Tool | What It Does |
|------|-------------|
| `camera.snap` | Take a photo |
| `camera.clip` | Record a short video |
| `screen.record` | Record the screen |
| `location.get` | Get current location |

### Communication
| Tool | What It Does |
|------|-------------|
| `send` | Send a message to a channel |
| `sessions_send` | Message another session |

### Automation
| Tool | What It Does |
|------|-------------|
| `cron` | Schedule tasks |
| `webhook` | Handle incoming webhooks |

## Sessions: Conversation Memory

Each conversation has a **session** that remembers:

- All messages exchanged
- Context about the user
- Any state the agent created

```
Session: whatsapp/+1234567890/main
├── Created: 2024-01-15 10:00:00
├── Message count: 47
├── Last activity: 2024-01-16 15:30:00
└── Context: 
    ├── User prefers brief responses
    ├── Working on a Python project
    └── Mentioned meeting tomorrow at 3pm
```

### Session Commands

Users can control their session via chat commands:

| Command | What It Does |
|---------|-------------|
| `/new` or `/reset` | Start a fresh conversation |
| `/compact` | Summarize and compress history |
| `/status` | Show session info |
| `/think high` | Set AI thinking level |
| `/verbose on` | Show detailed responses |

## Key Files

Agent code lives in `src/agents/`:

```
src/agents/
├── pi-embedded-runner/
│   ├── run.ts              # Main agent runner
│   ├── tools/              # Tool implementations
│   │   ├── bash.ts
│   │   ├── read.ts
│   │   ├── write.ts
│   │   ├── browser.ts
│   │   └── ...
│   └── session/            # Session management
├── system-prompt/
│   ├── builder.ts          # Constructs the system prompt
│   └── templates/          # Prompt templates
└── ...
```

## The System Prompt

The system prompt tells the AI who it is and what it can do:

```typescript
// Simplified from src/agents/system-prompt/builder.ts

function buildSystemPrompt(config: Config) {
  return `
You are OpenClaw, a personal AI assistant.

## Your Capabilities
- Run bash commands to interact with the system
- Read and write files
- Browse the web
- Control connected devices (camera, screen, etc.)

## Guidelines
- Be helpful and concise
- Ask for clarification when needed
- Use tools proactively to help the user

## User Context
${config.userContext || 'No additional context provided.'}

## Available Tools
${formatToolList(config.tools)}
  `;
}
```

## Skills: Extending the Agent

Skills are markdown files that teach the agent new abilities:

```markdown
# Weather Skill

When the user asks about weather:
1. Use the browser tool to visit weather.com
2. Search for their location
3. Extract the current conditions
4. Report back in a friendly format

Example:
User: "What's the weather in NYC?"
You: Let me check... It's currently 65°F and partly cloudy in New York City.
```

Skills live in `~/.openclaw/workspace/skills/` and are automatically loaded.

## Model Configuration

The Agent supports multiple AI providers:

```json5
// In openclaw.json
{
  "agent": {
    // Anthropic models
    "model": "anthropic/claude-opus-4-5",
    // or "anthropic/claude-sonnet-4"
    
    // OpenAI models
    // "model": "openai/gpt-5"
    
    // Thinking level (how much the AI "reasons")
    "thinkingLevel": "medium"  // off, minimal, low, medium, high, xhigh
  }
}
```

## Code Example: Running the Agent

```typescript
// Simplified from src/agents/pi-embedded-runner/run.ts

async function runAgent(params: AgentParams) {
  // 1. Load the session
  const session = await loadSession(params.sessionKey);
  
  // 2. Build the prompt
  const systemPrompt = buildSystemPrompt(config);
  
  // 3. Add the new message to history
  session.history.push({
    role: 'user',
    content: params.message
  });
  
  // 4. Call the AI
  const response = await ai.chat({
    model: config.agent.model,
    systemPrompt,
    messages: session.history,
    tools: availableTools
  });
  
  // 5. Handle tool calls if any
  while (response.toolCalls.length > 0) {
    for (const call of response.toolCalls) {
      const result = await executeTool(call);
      session.history.push({
        role: 'tool',
        content: result
      });
    }
    // Get next response
    response = await ai.chat({ ... });
  }
  
  // 6. Save the session
  session.history.push({
    role: 'assistant',
    content: response.text
  });
  await saveSession(session);
  
  // 7. Return the response
  return response.text;
}
```

## Tool Policies: Security

Not all tools are available to all sessions:

```json5
{
  "agents": {
    "defaults": {
      "sandbox": {
        "mode": "non-main",  // Sandbox non-DM sessions
        "allowlist": ["bash", "read", "write"],
        "denylist": ["browser", "nodes"]
      }
    }
  }
}
```

| Mode | Description |
|------|-------------|
| `off` | No sandboxing |
| `non-main` | Sandbox group chats, not DMs |
| `all` | Sandbox everything |

## Key Concepts Recap

| Concept | Description |
|---------|-------------|
| **Agent** | The AI brain that processes messages |
| **Tool** | An action the agent can take |
| **Session** | Conversation memory and state |
| **System Prompt** | Instructions that define the agent |
| **Skill** | A markdown file teaching new abilities |
| **Model** | The underlying AI (Claude, GPT) |

---

**Next:** [05-channels.md](./05-channels.md) — How OpenClaw connects to WhatsApp, Telegram, and other messaging apps.

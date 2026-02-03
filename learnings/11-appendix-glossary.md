# Appendix: Glossary of Technical Terms

This glossary explains technical terms used throughout the learning guide, organized from basic to advanced concepts.

---

## Basic Concepts

### API (Application Programming Interface)
A way for two programs to talk to each other. Like a waiter in a restaurant — you (the program) tell the waiter (API) what you want, and the waiter brings it from the kitchen (another program).

```
┌─────────┐     ┌─────────┐     ┌─────────┐
│   You   │────►│   API   │────►│ Kitchen │
│ (client)│     │ (waiter)│     │ (server)│
└─────────┘     └─────────┘     └─────────┘
```

### CLI (Command Line Interface)
A text-based way to interact with a program by typing commands instead of clicking buttons.

```
$ openclaw status       ← You type this
Gateway: running        ← Program responds
Channels: 3 connected
```

### JSON (JavaScript Object Notation)
A way to format data that's easy for both humans and computers to read.

```json
{
  "name": "John",
  "age": 30,
  "hobbies": ["reading", "coding"]
}
```

### WebSocket
A persistent two-way connection between a client and server. Unlike HTTP (which is like sending letters), WebSocket is like a phone call — the line stays open.

```
HTTP (Request-Response):
Client ──request──► Server
Client ◄──response── Server
(connection closes)

WebSocket (Persistent):
Client ◄─────────────► Server
       (stays open)
       ◄─ messages ─►
```

---

## Programming Concepts

### TypeScript
JavaScript with types. Types help catch errors before code runs.

```typescript
// JavaScript (no types)
function add(a, b) {
  return a + b;
}
add("1", "2")  // Returns "12" (oops!)

// TypeScript (with types)
function add(a: number, b: number): number {
  return a + b;
}
add("1", "2")  // Error! Must be numbers
```

### ESM (ES Modules)
The modern way JavaScript organizes code into reusable pieces.

```javascript
// math.js (exporting)
export function add(a, b) { return a + b; }

// app.js (importing)
import { add } from './math.js';
console.log(add(1, 2));  // 3
```

### Async/Await
A way to handle operations that take time (like network requests) without blocking.

```javascript
// Without async (callback hell)
getData(function(data) {
  processData(data, function(result) {
    saveResult(result, function() {
      console.log('Done!');
    });
  });
});

// With async/await (clean!)
async function doWork() {
  const data = await getData();
  const result = await processData(data);
  await saveResult(result);
  console.log('Done!');
}
```

### Event Emitter
A pattern where one part of code can broadcast events, and other parts can listen.

```
┌─────────────────────────────────────────────────────────┐
│                   EVENT EMITTER                         │
│                                                         │
│   Emitter                      Listeners                │
│   ┌─────────┐                  ┌─────────┐             │
│   │ Channel │──emit('message')─►│ Handler │             │
│   └─────────┘                  └─────────┘             │
│        │                       ┌─────────┐             │
│        └───emit('message')────►│ Logger  │             │
│                                └─────────┘             │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### Dependency Injection
Passing dependencies to a function instead of creating them inside. Makes testing easier.

```javascript
// Hard to test (creates its own dependencies)
function sendEmail() {
  const client = new EmailClient();  // Stuck with real client
  client.send(...);
}

// Easy to test (dependencies injected)
function sendEmail(client) {
  client.send(...);  // Can pass fake client for testing
}
```

---

## Networking Concepts

### Port
A number that identifies a specific service on a computer. Like apartment numbers in a building.

```
Computer (Building)
├── Port 80   → Web server (HTTP)
├── Port 443  → Secure web (HTTPS)
├── Port 18789 → OpenClaw Gateway
└── Port 22   → SSH
```

### Loopback / localhost
A special address (127.0.0.1) that means "this computer." Traffic stays local, never goes to the network.

```
┌─────────────────────────────────────┐
│           Your Computer             │
│                                     │
│   App A ──127.0.0.1:18789──► App B  │
│          (stays inside)             │
│                                     │
└─────────────────────────────────────┘
```

### Protocol
Rules for how data is formatted and exchanged. Like grammar rules for a language.

```
HTTP Protocol:
GET /page.html HTTP/1.1
Host: example.com

OpenClaw Protocol:
{ "type": "req", "method": "agent", "params": {...} }
```

### RPC (Remote Procedure Call)
Calling a function on a remote computer as if it were local.

```
Your Code                    Remote Server
─────────────────────────────────────────────
result = add(1, 2)  ──────►  function add(a, b)
                             { return a + b; }
                    ◄──────  
result = 3                   returns 3
```

---

## AI/LLM Concepts

### LLM (Large Language Model)
A type of AI trained on massive amounts of text that can understand and generate human language. Examples: Claude, GPT, Llama.

```
┌─────────────────────────────────────────────────────────┐
│                    HOW AN LLM WORKS                     │
│                                                         │
│   Input: "What's the capital of France?"               │
│                     │                                   │
│                     ▼                                   │
│   ┌─────────────────────────────────────────────────┐  │
│   │  Neural Network (billions of parameters)        │  │
│   │  trained on internet text, books, etc.          │  │
│   └─────────────────────────────────────────────────┘  │
│                     │                                   │
│                     ▼                                   │
│   Output: "The capital of France is Paris."            │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### Token
The smallest unit an LLM processes. Usually a word or part of a word.

```
"Hello, world!" = ["Hello", ",", " world", "!"] = 4 tokens

"Unbelievable" = ["Un", "believ", "able"] = 3 tokens
```

### Context Window
How much text an LLM can "remember" at once. Measured in tokens.

```
┌──────────────────────────────────────────────────────┐
│              CONTEXT WINDOW (e.g., 200K tokens)      │
│                                                      │
│  ┌────────────────────────────────────────────────┐ │
│  │ System prompt + conversation history + new msg │ │
│  │                                                │ │
│  │ Everything in here is "visible" to the AI     │ │
│  └────────────────────────────────────────────────┘ │
│                                                      │
│  │◄──────────── fits in window ─────────────────►│  │
│                                                      │
└──────────────────────────────────────────────────────┘
```

### System Prompt
Instructions that define how an AI behaves. Like giving someone a job description.

```
System Prompt: "You are OpenClaw, a helpful AI assistant.
               Be concise. Use tools proactively."

User: "What time is it?"

AI: (knows to be helpful, concise, use tools)
    → Uses time tool
    → "It's 3:45 PM."
```

### Tool Calling / Function Calling
When an AI decides to use an external tool to accomplish a task.

```
┌─────────────────────────────────────────────────────────┐
│                    TOOL CALLING                         │
│                                                         │
│   User: "What's the weather?"                          │
│                     │                                   │
│                     ▼                                   │
│   AI thinks: "I need real-time data, let me use        │
│               the weather tool"                         │
│                     │                                   │
│                     ▼                                   │
│   AI outputs: {                                         │
│     "tool": "get_weather",                             │
│     "params": { "location": "San Francisco" }          │
│   }                                                     │
│                     │                                   │
│                     ▼                                   │
│   System executes tool, returns: "72°F, Sunny"         │
│                     │                                   │
│                     ▼                                   │
│   AI: "It's 72°F and sunny in San Francisco!"          │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### Streaming
Sending data piece by piece instead of all at once. For AI, this means showing words as they're generated.

```
Without streaming:
User: "Tell me a story"
[wait 10 seconds...]
AI: "Once upon a time, there was a brave knight..."

With streaming:
User: "Tell me a story"
AI: "Once" → "upon" → "a" → "time," → "there" → ...
     (appears word by word in real-time)
```

---

## OpenClaw-Specific Terms

### Gateway
The central server that coordinates all of OpenClaw. Like the brain stem connecting everything.

```
┌─────────────────────────────────────────────────────────┐
│                      GATEWAY                            │
│                                                         │
│   ┌─────────┐                                          │
│   │WhatsApp │─┐                                        │
│   └─────────┘ │    ┌──────────────────┐                │
│   ┌─────────┐ │    │                  │    ┌────────┐  │
│   │Telegram │─┼───►│     GATEWAY      │───►│ Agent  │  │
│   └─────────┘ │    │                  │    └────────┘  │
│   ┌─────────┐ │    └──────────────────┘                │
│   │ Discord │─┘           ▲                            │
│   └─────────┘             │                            │
│                      ┌────┴────┐                       │
│                      │ Mac App │                       │
│                      └─────────┘                       │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### Channel
A connection to a messaging platform (WhatsApp, Telegram, etc.).

### Session
A conversation with its full history and context. Identified by a session key.

```
Session Key Format:
{channel}/{account}/{peer}

Examples:
whatsapp/+1234567890/main     ← DM with +1234567890
telegram/bot123/group_456     ← Telegram group
discord/mybot/dm_user789      ← Discord DM
```

### Node
A device that connects to the Gateway and can perform actions (take photos, record screen, etc.).

```
┌─────────────────────────────────────────────────────────┐
│                        NODES                            │
│                                                         │
│   ┌─────────┐      ┌─────────┐      ┌─────────┐       │
│   │  Mac    │      │  iPhone │      │ Android │       │
│   │  Node   │      │  Node   │      │  Node   │       │
│   └────┬────┘      └────┬────┘      └────┬────┘       │
│        │                │                │             │
│        │   WebSocket    │   WebSocket    │             │
│        └────────────────┼────────────────┘             │
│                         ▼                              │
│                   ┌──────────┐                        │
│                   │ Gateway  │                        │
│                   └──────────┘                        │
│                                                         │
│   Each node exposes capabilities:                      │
│   • camera.snap    (take photo)                        │
│   • camera.clip    (record video)                      │
│   • screen.record  (record screen)                     │
│   • location.get   (get GPS)                           │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### Pairing
The security process where a new contact must be approved before they can talk to the bot.

```
┌─────────────────────────────────────────────────────────┐
│                     PAIRING FLOW                        │
│                                                         │
│   Stranger sends message                                │
│         │                                               │
│         ▼                                               │
│   ┌─────────────────────────────────────────────────┐  │
│   │  "Hi bot!"                                      │  │
│   └─────────────────────────────────────────────────┘  │
│         │                                               │
│         ▼                                               │
│   Gateway checks: Is this person allowed?               │
│         │                                               │
│         ▼ (No)                                          │
│   ┌─────────────────────────────────────────────────┐  │
│   │  "🔐 Pairing required. Code: ABC123"            │  │
│   │  "Ask owner: openclaw pairing approve ABC123"   │  │
│   └─────────────────────────────────────────────────┘  │
│         │                                               │
│         ▼                                               │
│   Owner runs: openclaw pairing approve telegram ABC123  │
│         │                                               │
│         ▼                                               │
│   Stranger is now approved! ✓                          │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### Skill
A markdown file that teaches the agent new abilities or knowledge.

```markdown
# Example Skill: Email Helper

When the user asks about emails:
1. Use the Gmail API to fetch recent emails
2. Summarize the important ones
3. Ask if they want to reply to any

Keywords: email, inbox, messages, gmail
```

### Plugin / Extension
Code that adds new features to OpenClaw without modifying the core.

```
┌─────────────────────────────────────────────────────────┐
│                    PLUGIN SYSTEM                        │
│                                                         │
│   Core OpenClaw                                         │
│   ┌─────────────────────────────────────────────────┐  │
│   │  Gateway + Agent + Channels                     │  │
│   └──────────────────────┬──────────────────────────┘  │
│                          │                              │
│                          │ Plugin Interface             │
│                          │                              │
│   ┌──────────┐  ┌──────────┐  ┌──────────┐            │
│   │ MS Teams │  │  Matrix  │  │  Voice   │            │
│   │ Plugin   │  │  Plugin  │  │  Plugin  │            │
│   └──────────┘  └──────────┘  └──────────┘            │
│                                                         │
│   Plugins can add:                                      │
│   • New channels (MS Teams, Matrix)                    │
│   • New tools (voice calling)                          │
│   • New services (background tasks)                    │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## Infrastructure Terms

### Daemon
A program that runs in the background, always on, without user interaction.

```
┌─────────────────────────────────────────────────────────┐
│                       DAEMON                            │
│                                                         │
│   Regular Program:                                      │
│   $ ./myprogram                                        │
│   [runs]                                                │
│   [you close terminal → program stops]                 │
│                                                         │
│   Daemon:                                               │
│   $ ./myprogram --daemon                               │
│   [runs in background]                                  │
│   [you close terminal → still running]                 │
│   [computer restarts → starts automatically]           │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### launchd / systemd
System services that manage daemons on macOS (launchd) and Linux (systemd).

### Docker
A way to package an application with all its dependencies so it runs the same everywhere.

```
┌─────────────────────────────────────────────────────────┐
│                       DOCKER                            │
│                                                         │
│   Without Docker:                                       │
│   "Works on my machine!" 🤷                            │
│   Different Node versions, missing deps, etc.          │
│                                                         │
│   With Docker:                                          │
│   ┌───────────────────────────────────────────────┐    │
│   │  Container                                    │    │
│   │  ┌─────────────────────────────────────────┐ │    │
│   │  │ Node 22 + OpenClaw + all dependencies   │ │    │
│   │  │ (isolated, reproducible environment)    │ │    │
│   │  └─────────────────────────────────────────┘ │    │
│   └───────────────────────────────────────────────┘    │
│   Same container runs identically everywhere           │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### Tailscale
A VPN service that creates a private network between your devices. Makes remote access easy and secure.

```
┌─────────────────────────────────────────────────────────┐
│                     TAILSCALE                           │
│                                                         │
│   Your Tailnet (private network)                       │
│   ┌─────────────────────────────────────────────────┐  │
│   │                                                 │  │
│   │   ┌────────┐         ┌────────┐               │  │
│   │   │ Laptop │◄───────►│ Server │               │  │
│   │   │ (home) │         │ (cloud)│               │  │
│   │   └────────┘         └────────┘               │  │
│   │        ▲                                       │  │
│   │        │                                       │  │
│   │        ▼                                       │  │
│   │   ┌────────┐                                   │  │
│   │   │ Phone  │                                   │  │
│   │   │ (cafe) │                                   │  │
│   │   └────────┘                                   │  │
│   │                                                 │  │
│   │   All connected securely, even across internet │  │
│   └─────────────────────────────────────────────────┘  │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## Development Tools

### npm / pnpm / bun
Package managers for JavaScript/TypeScript. They install and manage dependencies.

```bash
# npm (original)
npm install express

# pnpm (faster, saves disk space)
pnpm install express

# bun (fastest, also a runtime)
bun install express
```

### Vitest
A fast testing framework for JavaScript/TypeScript.

```typescript
import { test, expect } from 'vitest';

test('adds numbers', () => {
  expect(1 + 2).toBe(3);
});
```

### TypeBox
A library for defining TypeScript types that also work as JSON Schema validators.

```typescript
import { Type } from '@sinclair/typebox';

const PersonSchema = Type.Object({
  name: Type.String(),
  age: Type.Number()
});

// This is both a TypeScript type AND a JSON Schema
```

### Oxlint / Oxfmt
Fast linter and formatter for JavaScript/TypeScript. Catches errors and enforces code style.

---

## Quick Reference Table

| Term | One-Line Definition |
|------|---------------------|
| **API** | A way for programs to communicate |
| **CLI** | Text-based interface (type commands) |
| **JSON** | Data format: `{"key": "value"}` |
| **WebSocket** | Persistent two-way connection |
| **TypeScript** | JavaScript with types |
| **Async/Await** | Handle slow operations cleanly |
| **LLM** | AI that understands language (Claude, GPT) |
| **Token** | Smallest unit an LLM processes |
| **Gateway** | OpenClaw's central server |
| **Channel** | Connection to a messaging app |
| **Session** | A conversation with history |
| **Node** | Device that performs actions |
| **Pairing** | Security approval for new contacts |
| **Skill** | Markdown file teaching the agent |
| **Plugin** | Code extending OpenClaw |
| **Daemon** | Background process, always running |

---

**Back to:** [00-index.md](./00-index.md)

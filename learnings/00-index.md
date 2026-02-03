# OpenClaw Learning Guide

Welcome! This guide will help you understand the OpenClaw codebase from the ground up.

## What is OpenClaw? (30-Second Version)

```
╔════════════════════════════════════════════════════════════════════════╗
║                         OPENCLAW IN A NUTSHELL                         ║
╠════════════════════════════════════════════════════════════════════════╣
║                                                                        ║
║   YOU send a message                    AI responds                    ║
║   on WhatsApp/Telegram/etc.             on the same app                ║
║                                                                        ║
║   ┌──────────────┐                      ┌──────────────┐              ║
║   │  "What's     │                      │ "It's 72°F   │              ║
║   │   the        │ ──────────────────►  │  and sunny   │              ║
║   │   weather?"  │                      │  in SF! ☀️"   │              ║
║   └──────────────┘                      └──────────────┘              ║
║         │                                      ▲                       ║
║         │         ┌────────────────────┐       │                       ║
║         └────────►│     YOUR COMPUTER  │───────┘                       ║
║                   │                    │                               ║
║                   │  ┌──────────────┐  │                               ║
║                   │  │   Gateway    │  │  ← Control hub               ║
║                   │  └──────┬───────┘  │                               ║
║                   │         │          │                               ║
║                   │  ┌──────▼───────┐  │                               ║
║                   │  │    Agent     │  │  ← AI brain (Claude/GPT)     ║
║                   │  └──────┬───────┘  │                               ║
║                   │         │          │                               ║
║                   │  ┌──────▼───────┐  │                               ║
║                   │  │    Tools     │  │  ← Browser, files, etc.      ║
║                   │  └──────────────┘  │                               ║
║                   └────────────────────┘                               ║
║                                                                        ║
║   OpenClaw = Personal AI assistant running on YOUR machine,            ║
║              responding through YOUR messaging apps.                   ║
║                                                                        ║
╚════════════════════════════════════════════════════════════════════════╝
```

## Learning Path

Start with document 01 and work your way through. Each document builds on the previous ones.

| # | Document | What You'll Learn |
|---|----------|-------------------|
| 01 | [What is OpenClaw?](./01-what-is-openclaw.md) | The big picture - what this thing does |
| 02 | [The Big Picture](./02-the-big-picture.md) | Architecture overview with diagrams |
| 03 | [The Gateway](./03-the-gateway.md) | The heart of the system |
| 04 | [The Agent](./04-the-agent.md) | The AI brain that responds to messages |
| 05 | [Channels](./05-channels.md) | How OpenClaw talks to WhatsApp, Telegram, etc. |
| 06 | [Native Apps](./06-native-apps.md) | macOS, iOS, and Android apps |
| 07 | [Plugins & Extensions](./07-plugins-and-extensions.md) | How to extend OpenClaw |
| 08 | [CLI & Commands](./08-cli-and-commands.md) | The command-line interface |
| 09 | [Code Walkthrough](./09-code-walkthrough.md) | Key files and patterns |
| 10 | [Data Flow](./10-data-flow.md) | How messages flow through the system |

## Appendices

| # | Document | What It Contains |
|---|----------|------------------|
| 11 | [Glossary](./11-appendix-glossary.md) | Technical terms explained (ELI5 style) |
| 12 | [Visual Architecture](./12-visual-architecture.md) | ASCII diagrams of everything |

## Quick Reference

### Key Directories

```
openclaw/
├── src/           # Core TypeScript source code
├── apps/          # Native apps (macOS, iOS, Android)
├── extensions/    # Channel plugins and features
├── docs/          # Documentation (600+ files)
├── skills/        # Agent skills (markdown files)
└── ui/            # Web UI components
```

### Key Commands

```bash
# Install and run
npm install -g openclaw@latest
openclaw onboard --install-daemon

# Development
pnpm install
pnpm build
pnpm test

# Run the gateway
openclaw gateway --port 18789 --verbose
```

### Tech Stack

- **Runtime**: Node.js 22+
- **Language**: TypeScript (ESM)
- **Mobile**: Swift (iOS/macOS), Kotlin (Android)
- **Testing**: Vitest
- **Linting**: Oxlint + Oxfmt

---

Ready to start? Head to [01-what-is-openclaw.md](./01-what-is-openclaw.md)!

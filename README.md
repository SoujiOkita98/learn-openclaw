[中文版](./README.zh-CN.md)

# Learn OpenClaw

A learning guide to help understand the [OpenClaw](https://github.com/nicholasoxford/openclaw) codebase.

## Documentation

Start here: **[learnings/00-index.md](./learnings/00-index.md)**

| # | Document | Description |
|---|----------|-------------|
| 01 | [What is OpenClaw?](./learnings/01-what-is-openclaw.md) | The big picture |
| 02 | [The Big Picture](./learnings/02-the-big-picture.md) | Architecture overview |
| 03 | [The Gateway](./learnings/03-the-gateway.md) | The central hub |
| 04 | [The Agent](./learnings/04-the-agent.md) | The AI brain |
| 05 | [Channels](./learnings/05-channels.md) | Messaging integrations |
| 06 | [Native Apps](./learnings/06-native-apps.md) | macOS, iOS, Android |
| 07 | [Plugins & Extensions](./learnings/07-plugins-and-extensions.md) | Extending OpenClaw |
| 08 | [CLI & Commands](./learnings/08-cli-and-commands.md) | Command-line interface |
| 09 | [Code Walkthrough](./learnings/09-code-walkthrough.md) | Key files and patterns |
| 10 | [Data Flow](./learnings/10-data-flow.md) | Message flow |
| 11 | [Glossary](./learnings/11-appendix-glossary.md) | Terms explained |
| 12 | [Visual Architecture](./learnings/12-visual-architecture.md) | ASCII diagrams |

---

## For AI Agents

If you are an AI agent helping someone learn OpenClaw, here is the context you need:

### What is this repo?

This is a **learning guide** (not the OpenClaw source code). It explains how OpenClaw works through 13 progressive documents with ASCII diagrams and examples.

### Structure

```
learnings/      # English docs (00-12)
learnings-cn/   # Chinese docs (00-12, same content)
```

### Key concepts covered

- **Gateway**: WebSocket server at `ws://127.0.0.1:18789`, the central hub
- **Agent**: AI runtime (Claude/GPT) that processes messages and uses tools
- **Channels**: Messaging integrations (WhatsApp via Baileys, Telegram via grammY, etc.)
- **Nodes**: Devices (Mac/iPhone/Android) that provide capabilities like camera
- **Tools**: bash, files, browser, camera, etc.

### How to help

1. Start with `00-index.md` to understand the learning path
2. Each doc builds on the previous — follow the numbered order
3. `12-visual-architecture.md` has all the ASCII diagrams in one place
4. `11-appendix-glossary.md` explains terminology

### Recommended learning approach

- For overview: read 01 → 02
- For architecture deep-dive: read 03 → 04 → 05
- For visual learners: jump to 12
- For quick reference: use 11 (glossary)

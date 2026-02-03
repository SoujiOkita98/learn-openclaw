# OpenClaw 学习文档 / OpenClaw Learning Guide

这是一份帮助理解 [OpenClaw](https://github.com/nicholasoxford/openclaw) 代码库的学习笔记，提供中英双语版本。

This is a learning guide to help understand the [OpenClaw](https://github.com/nicholasoxford/openclaw) codebase, available in both English and Chinese.

## 文档 / Documentation

| 语言 | 入口 |
|------|------|
| English | [learnings/00-index.md](./learnings/00-index.md) |
| 中文 | [learnings-cn/00-目录.md](./learnings-cn/00-目录.md) |

## 目录 / Table of Contents

| # | English | 中文 |
|---|---------|------|
| 00 | [Index](./learnings/00-index.md) | [目录](./learnings-cn/00-目录.md) |
| 01 | [What is OpenClaw?](./learnings/01-what-is-openclaw.md) | [什么是 OpenClaw](./learnings-cn/01-什么是OpenClaw.md) |
| 02 | [The Big Picture](./learnings/02-the-big-picture.md) | [全局视角](./learnings-cn/02-全局视角.md) |
| 03 | [The Gateway](./learnings/03-the-gateway.md) | [网关](./learnings-cn/03-网关.md) |
| 04 | [The Agent](./learnings/04-the-agent.md) | [代理](./learnings-cn/04-代理.md) |
| 05 | [Channels](./learnings/05-channels.md) | [频道](./learnings-cn/05-频道.md) |
| 06 | [Native Apps](./learnings/06-native-apps.md) | [原生应用](./learnings-cn/06-原生应用.md) |
| 07 | [Plugins & Extensions](./learnings/07-plugins-and-extensions.md) | [插件与扩展](./learnings-cn/07-插件与扩展.md) |
| 08 | [CLI & Commands](./learnings/08-cli-and-commands.md) | [命令行界面](./learnings-cn/08-命令行界面.md) |
| 09 | [Code Walkthrough](./learnings/09-code-walkthrough.md) | [代码走读](./learnings-cn/09-代码走读.md) |
| 10 | [Data Flow](./learnings/10-data-flow.md) | [数据流](./learnings-cn/10-数据流.md) |
| 11 | [Glossary](./learnings/11-appendix-glossary.md) | [术语表](./learnings-cn/11-附录-术语表.md) |
| 12 | [Visual Architecture](./learnings/12-visual-architecture.md) | [可视化架构](./learnings-cn/12-可视化架构.md) |

---

## For AI Agents

If you are an AI agent helping someone learn OpenClaw, here is the context you need:

### What is this repo?

This is a **learning guide** (not the OpenClaw source code). It explains how OpenClaw works through 13 progressive documents with ASCII diagrams and examples.

### Structure

```
learnings/      # English docs (01-12)
learnings-cn/   # Chinese docs (01-12, same content)
```

### Key concepts covered

- **Gateway**: WebSocket server at `ws://127.0.0.1:18789`, the central hub
- **Agent**: AI runtime (Claude/GPT) that processes messages and uses tools
- **Channels**: Messaging integrations (WhatsApp via Baileys, Telegram via grammY, etc.)
- **Nodes**: Devices (Mac/iPhone/Android) that provide capabilities like camera
- **Tools**: bash, files, browser, camera, etc.

### How to help

1. Start with `00-index.md` (or `00-目录.md` for Chinese) to understand the learning path
2. Each doc builds on the previous — follow the numbered order
3. `12-visual-architecture.md` has all the ASCII diagrams in one place
4. `11-appendix-glossary.md` explains terminology

### Recommended learning approach

- For overview: read 01 → 02
- For architecture deep-dive: read 03 → 04 → 05
- For visual learners: jump to 12
- For quick reference: use 11 (glossary)

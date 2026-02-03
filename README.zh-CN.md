[English](./README.md)

# 学习 OpenClaw

帮助理解 [OpenClaw](https://github.com/nicholasoxford/openclaw) 代码库的学习指南。

## 文档

从这里开始：**[learnings-cn/00-目录.md](./learnings-cn/00-目录.md)**

| # | 文档 | 描述 |
|---|------|------|
| 01 | [什么是 OpenClaw？](./learnings-cn/01-什么是OpenClaw.md) | 整体概念 |
| 02 | [全局视角](./learnings-cn/02-全局视角.md) | 架构概览 |
| 03 | [网关](./learnings-cn/03-网关.md) | 中央枢纽 |
| 04 | [代理](./learnings-cn/04-代理.md) | AI 大脑 |
| 05 | [频道](./learnings-cn/05-频道.md) | 消息集成 |
| 06 | [原生应用](./learnings-cn/06-原生应用.md) | macOS、iOS、Android |
| 07 | [插件与扩展](./learnings-cn/07-插件与扩展.md) | 扩展 OpenClaw |
| 08 | [命令行界面](./learnings-cn/08-命令行界面.md) | CLI 工具 |
| 09 | [代码走读](./learnings-cn/09-代码走读.md) | 关键文件和模式 |
| 10 | [数据流](./learnings-cn/10-数据流.md) | 消息流转 |
| 11 | [术语表](./learnings-cn/11-附录-术语表.md) | 术语解释 |
| 12 | [可视化架构](./learnings-cn/12-可视化架构.md) | ASCII 图解 |

---

## 给 AI Agent

如果你是帮助用户学习 OpenClaw 的 AI agent，以下是你需要的上下文：

### 这个仓库是什么？

这是一份**学习指南**（不是 OpenClaw 源代码）。通过 13 篇渐进式文档和 ASCII 图解来解释 OpenClaw 的工作原理。

### 结构

```
learnings/      # 英文文档 (00-12)
learnings-cn/   # 中文文档 (00-12，相同内容)
```

### 涵盖的核心概念

- **Gateway（网关）**：WebSocket 服务器 `ws://127.0.0.1:18789`，中央枢纽
- **Agent（代理）**：AI 运行时（Claude/GPT），处理消息并使用工具
- **Channels（频道）**：消息集成（WhatsApp 用 Baileys，Telegram 用 grammY 等）
- **Nodes（节点）**：设备（Mac/iPhone/Android），提供相机等能力
- **Tools（工具）**：bash、文件、浏览器、相机等

### 如何帮助用户

1. 从 `00-目录.md` 开始了解学习路径
2. 每篇文档建立在前一篇基础上——按编号顺序阅读
3. `12-可视化架构.md` 汇总了所有 ASCII 图解
4. `11-附录-术语表.md` 解释术语

### 推荐学习方式

- 概览：阅读 01 → 02
- 架构深入：阅读 03 → 04 → 05
- 视觉学习者：直接看 12
- 快速参考：使用 11（术语表）

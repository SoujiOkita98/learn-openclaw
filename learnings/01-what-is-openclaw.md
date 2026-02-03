# What is OpenClaw?

## ELI5 (Explain Like I'm 5)

Imagine you have a really smart robot friend that lives in your computer. This robot can talk to you through WhatsApp, Telegram, Slack, Discord, or any messaging app you already use.

**OpenClaw is that robot friend.**

When you send a message to your friend on WhatsApp, OpenClaw reads it, thinks about what you said (using AI like Claude or GPT), and sends back a helpful response — all automatically!

## A Bit More Technical

OpenClaw is a **personal AI assistant** that:

1. **Runs on YOUR computer** (not in the cloud)
2. **Connects to messaging apps** you already use
3. **Uses AI** (like Claude, GPT) to understand and respond
4. **Runs 24/7** once you set it up

### Why "Personal"?

Unlike ChatGPT where you go to a website, OpenClaw brings the AI to *you* — wherever you already are (WhatsApp, Telegram, etc.). It's YOUR assistant, running on YOUR machine.

## What Can It Do?

```
You (on WhatsApp): "Hey, what's on my calendar today?"
OpenClaw: "You have 3 meetings today: standup at 9am, 
          design review at 2pm, and 1:1 with Sarah at 4pm."

You (on Telegram): "Remind me to call mom tomorrow at 5pm"
OpenClaw: "Got it! I'll remind you tomorrow at 5pm to call mom."

You (on Discord): "Summarize my last 10 emails"
OpenClaw: [Summarizes your emails]
```

## The Core Idea

```
┌─────────────────────────────────────────────────────────┐
│                    YOUR COMPUTER                        │
│                                                         │
│  ┌─────────┐     ┌─────────┐     ┌─────────┐          │
│  │WhatsApp │     │Telegram │     │ Discord │  ...      │
│  └────┬────┘     └────┬────┘     └────┬────┘          │
│       │               │               │                 │
│       └───────────────┼───────────────┘                 │
│                       ▼                                 │
│              ┌─────────────────┐                       │
│              │    GATEWAY      │  ← The "brain stem"   │
│              │  (Control Hub)  │                       │
│              └────────┬────────┘                       │
│                       │                                 │
│                       ▼                                 │
│              ┌─────────────────┐                       │
│              │     AGENT       │  ← The "brain"        │
│              │   (AI + Tools)  │    (Claude/GPT)       │
│              └─────────────────┘                       │
└─────────────────────────────────────────────────────────┘
```

## Key Vocabulary

| Term | What It Means |
|------|---------------|
| **Gateway** | The central hub that receives all messages and coordinates everything |
| **Agent** | The AI that thinks and responds (uses Claude, GPT, etc.) |
| **Channel** | A messaging platform (WhatsApp, Telegram, Slack, etc.) |
| **Node** | A device (your Mac, iPhone, Android) that can do things like take photos |
| **Session** | A conversation thread with memory |
| **Tool** | Something the AI can do (run code, browse web, check calendar) |
| **Skill** | A specialized ability you can add to the agent |

## Why Was This Built?

The creator wanted an AI assistant that:

- ✅ Runs locally (privacy!)
- ✅ Works on messaging apps they already use
- ✅ Can do real things (not just chat)
- ✅ Is always available
- ✅ Is extensible (add new features)

## The Name

**OpenClaw** 🦞 — It's a lobster-themed AI assistant! The mascot is a space lobster named Molty.

## What You Need to Run It

1. **Node.js 22+** (the runtime)
2. **A computer** (Mac, Linux, or Windows with WSL2)
3. **AI access** (Anthropic Claude or OpenAI subscription)
4. **Messaging accounts** (WhatsApp, Telegram, etc.)

## Quick Start (Just to See It Work)

```bash
# Install
npm install -g openclaw@latest

# Run the setup wizard
openclaw onboard --install-daemon

# Start the gateway
openclaw gateway --port 18789 --verbose

# Send a test message
openclaw agent --message "Hello, are you working?"
```

---

**Next:** [02-the-big-picture.md](./02-the-big-picture.md) — Let's zoom out and see how all the pieces fit together.

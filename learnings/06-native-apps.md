# Native Apps

## ELI5

The native apps are like **remote controls** for OpenClaw that live on your devices. They can:

- Control the Gateway (start/stop)
- Let you talk to the AI with your voice
- Show a visual "Canvas" the AI can draw on
- Take photos or record your screen when the AI asks

## The Apps

```
┌─────────────────────────────────────────────────────────────┐
│                     NATIVE APPS                             │
│                                                             │
│  ┌─────────────────┐  ┌─────────────────┐                  │
│  │   macOS App     │  │    iOS App      │                  │
│  │  (Menu Bar)     │  │    (Node)       │                  │
│  │                 │  │                 │                  │
│  │ • Gateway ctrl  │  │ • Voice Wake    │                  │
│  │ • Voice Wake    │  │ • Talk Mode     │                  │
│  │ • Talk Mode     │  │ • Canvas        │                  │
│  │ • Canvas        │  │ • Camera        │                  │
│  │ • WebChat       │  │ • Screen rec    │                  │
│  └────────┬────────┘  └────────┬────────┘                  │
│           │                    │                            │
│           │    WebSocket       │    WebSocket               │
│           └──────────┬─────────┘                            │
│                      │                                      │
│                      ▼                                      │
│           ┌─────────────────────┐                          │
│           │      GATEWAY        │                          │
│           │  (ws://127.0.0.1:   │                          │
│           │       18789)        │                          │
│           └─────────────────────┘                          │
│                      ▲                                      │
│                      │                                      │
│           ┌─────────────────────┐                          │
│           │   Android App       │                          │
│           │      (Node)         │                          │
│           │                     │                          │
│           │ • Talk Mode         │                          │
│           │ • Canvas            │                          │
│           │ • Camera            │                          │
│           │ • Screen rec        │                          │
│           └─────────────────────┘                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## macOS App

**Location:** `apps/macos/`
**Language:** Swift + SwiftUI

### Features

| Feature | Description |
|---------|-------------|
| **Menu Bar** | Lives in your menu bar, shows Gateway status |
| **Gateway Control** | Start/stop the Gateway |
| **Voice Wake** | Say "Hey Molty" to wake the assistant |
| **Talk Mode** | Continuous voice conversation overlay |
| **WebChat** | Built-in chat interface |
| **Canvas** | Visual workspace the AI can control |
| **Debug Tools** | Logs, events, connection info |

### Key Files

```
apps/macos/
├── Sources/
│   └── OpenClaw/
│       ├── OpenClawApp.swift       # Main app entry
│       ├── AppDelegate.swift       # App lifecycle
│       ├── Views/
│       │   ├── MenuBarView.swift   # Menu bar UI
│       │   ├── ChatView.swift      # Chat interface
│       │   ├── CanvasView.swift    # Canvas display
│       │   └── TalkModeView.swift  # Voice overlay
│       ├── Gateway/
│       │   ├── GatewayClient.swift # WebSocket client
│       │   └── GatewayManager.swift
│       ├── VoiceWake/
│       │   └── VoiceWakeManager.swift
│       └── ...
├── project.yml                     # XcodeGen project
└── ...
```

### Building the macOS App

```bash
# Generate Xcode project and open
pnpm mac:open

# Or build directly
cd apps/macos
xcodegen generate
xcodebuild -scheme OpenClaw -configuration Debug build
```

## iOS App

**Location:** `apps/ios/`
**Language:** Swift + SwiftUI

### Features

| Feature | Description |
|---------|-------------|
| **Node Mode** | Connects to Gateway as a device node |
| **Voice Wake** | "Hey Molty" wake word |
| **Talk Mode** | Continuous voice conversation |
| **Canvas** | Visual workspace |
| **Camera** | Take photos on AI request |
| **Screen Recording** | Record screen on AI request |
| **Bonjour Pairing** | Auto-discover nearby Gateway |

### Key Files

```
apps/ios/
├── Sources/
│   ├── OpenClawApp.swift           # Main app entry
│   ├── Views/
│   │   ├── MainView.swift
│   │   ├── CanvasView.swift
│   │   └── TalkModeView.swift
│   ├── Node/
│   │   ├── NodeClient.swift        # WebSocket connection
│   │   └── NodeCapabilities.swift  # What this device can do
│   └── ...
├── project.yml                      # XcodeGen project
└── ...
```

### Building the iOS App

```bash
# Generate project and open in Xcode
pnpm ios:open

# Build and run on simulator
pnpm ios:run
```

## Android App

**Location:** `apps/android/`
**Language:** Kotlin

### Features

| Feature | Description |
|---------|-------------|
| **Node Mode** | Connects to Gateway as a device node |
| **Talk Mode** | Voice conversation |
| **Canvas** | Visual workspace |
| **Camera** | Take photos on AI request |
| **Screen Recording** | Record screen on AI request |
| **SMS** (optional) | Send SMS messages |

### Key Files

```
apps/android/
├── app/
│   ├── src/main/
│   │   ├── java/ai/openclaw/android/
│   │   │   ├── MainActivity.kt
│   │   │   ├── node/
│   │   │   │   ├── NodeClient.kt
│   │   │   │   └── NodeCapabilities.kt
│   │   │   ├── canvas/
│   │   │   └── ...
│   │   └── res/
│   └── build.gradle.kts
└── ...
```

### Building the Android App

```bash
# Build and install on connected device
pnpm android:run

# Just build
pnpm android:assemble
```

## Nodes: Connecting to the Gateway

Apps connect to the Gateway as **nodes** — devices that can perform actions:

```typescript
// What a node tells the Gateway it can do
{
  role: "node",
  deviceId: "iphone-xyz",
  deviceName: "John's iPhone",
  capabilities: [
    "canvas.push",
    "canvas.snapshot",
    "camera.snap",
    "camera.clip",
    "screen.record",
    "location.get"
  ],
  permissions: {
    camera: "authorized",
    microphone: "authorized",
    location: "authorized"
  }
}
```

### Node Commands

The Gateway can send commands to nodes:

| Command | Description |
|---------|-------------|
| `canvas.push` | Display content on the Canvas |
| `canvas.snapshot` | Take a screenshot of the Canvas |
| `camera.snap` | Take a photo |
| `camera.clip` | Record a short video |
| `screen.record` | Record the screen |
| `location.get` | Get current GPS location |
| `system.run` | Run a command (macOS only) |
| `system.notify` | Show a notification |

## Shared Code: OpenClawKit

Common Swift code shared between macOS and iOS:

```
apps/shared/
├── OpenClawKit/
│   └── Sources/
│       └── OpenClawKit/
│           ├── Gateway/
│           │   ├── GatewayClient.swift    # WebSocket connection
│           │   ├── GatewayProtocol.swift  # Protocol types
│           │   └── GatewayModels.swift    # Generated from schema
│           ├── Canvas/
│           │   └── CanvasRenderer.swift
│           └── ...
└── ...
```

### Protocol Code Generation

Swift models are auto-generated from the Gateway's TypeBox schemas:

```bash
# Generate protocol schema (JSON Schema)
pnpm protocol:gen

# Generate Swift models from schema
pnpm protocol:gen:swift
```

This ensures the apps stay in sync with the Gateway protocol.

## Voice Wake

Always-on wake word detection ("Hey Molty"):

```
┌─────────────────────────────────────────────────────────────┐
│                      VOICE WAKE                             │
│                                                             │
│   Microphone                                                │
│       │                                                     │
│       ▼                                                     │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    │
│  │ Audio Input │───►│ Wake Word   │───►│ Speech-to-  │    │
│  │   Stream    │    │ Detection   │    │    Text     │    │
│  └─────────────┘    │ ("Hey Molty")│    └──────┬──────┘    │
│                     └─────────────┘           │            │
│                                               ▼            │
│                                    ┌─────────────────┐     │
│                                    │  Send to Agent  │     │
│                                    │ via Gateway     │     │
│                                    └─────────────────┘     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## Talk Mode

Continuous voice conversation:

```
┌─────────────────────────────────────────────────────────────┐
│                      TALK MODE                              │
│                                                             │
│   ┌──────────────────────────────────────────────────────┐ │
│   │                                                      │ │
│   │  "What's the weather?"     →  [processing...]        │ │
│   │                                                      │ │
│   │  "It's 72°F and sunny       ←  [speaking...]         │ │
│   │   in San Francisco"                                  │ │
│   │                                                      │ │
│   │  "Set a reminder for 3pm"   →  [processing...]       │ │
│   │                                                      │ │
│   └──────────────────────────────────────────────────────┘ │
│                                                             │
│   Uses ElevenLabs for text-to-speech                       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## Canvas: Visual Workspace

The Canvas is a display surface the AI can control:

```
┌─────────────────────────────────────────────────────────────┐
│                       CANVAS                                │
│                                                             │
│   The AI can:                                               │
│   • Push HTML/JavaScript content                           │
│   • Run interactive visualizations                         │
│   • Display images, charts, diagrams                       │
│   • Take snapshots to "see" what's displayed               │
│                                                             │
│   ┌─────────────────────────────────────────────────────┐  │
│   │                                                     │  │
│   │           [AI-controlled content here]              │  │
│   │                                                     │  │
│   │      Could be: a map, a chart, a game,             │  │
│   │      a dashboard, an interactive form...            │  │
│   │                                                     │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**A2UI (Agent-to-UI):** A system where the AI generates and controls UI dynamically.

## Permissions (macOS/iOS)

The apps need system permissions:

| Permission | What For |
|------------|----------|
| Microphone | Voice Wake, Talk Mode |
| Camera | Taking photos |
| Screen Recording | Recording screen |
| Location | GPS location |
| Notifications | Alerts and reminders |

## Building All Apps

```bash
# macOS
cd apps/macos && xcodegen generate && open OpenClaw.xcodeproj

# iOS
cd apps/ios && xcodegen generate && open OpenClaw.xcodeproj

# Android
cd apps/android && ./gradlew :app:installDebug
```

## Key Concepts Recap

| Concept | Description |
|---------|-------------|
| **Node** | A device that connects to Gateway and can perform actions |
| **Voice Wake** | Wake word detection ("Hey Molty") |
| **Talk Mode** | Continuous voice conversation |
| **Canvas** | Visual workspace AI can control |
| **OpenClawKit** | Shared Swift code between macOS/iOS |

---

**Next:** [07-plugins-and-extensions.md](./07-plugins-and-extensions.md) — How to extend OpenClaw with new features.

# Architecture Deep Dive

Now that you know *what* OpenClaw is, let's understand *how* it works under the hood. This knowledge will help you troubleshoot issues, customize behavior, and make informed decisions about your setup.

> **Important:** You don't need to memorize this — think of it as a reference map. When something breaks or you want to customize OpenClaw, come back to this lesson.

---

## The Big Picture: Gateway-Centric Architecture

OpenClaw uses a **hub-and-spoke** model with the Gateway at the center:

```mermaid
%%{init: {'theme': 'dark'}}%%
graph TB
    subgraph External [External World]
        WA[WhatsApp Web]
        TG[Telegram Bot API]
        DC[Discord Bot API]
        IM[iMessage / imsg]
    end
    
    subgraph Gateway [OpenClaw Gateway Process]
        direction TB
        GL[Gateway Listener]
        WS[WebSocket Server :18789]
        SM[Session Manager]
        RT[Router]
    end
    
    subgraph Agents [Agent Instances]
        A1[Main Agent]
        A2[Support Agent]
        A3[Custom Agent]
    end
    
    subgraph Storage [Local Storage]
        CF[Config<br/>~/.openclaw/openclaw.json]
        CR[Credentials<br/>~/.openclaw/credentials/]
        SE[Sessions<br/>~/.openclaw/agents/*/sessions/]
        WK[Workspace<br/>~/.openclaw/workspace]
    end
    
    subgraph Tools [Tool Runtime]
        BR[Browser]
        EX[Exec]
        FS[Files]
        W[Web]
        ND[Nodes]
    end
    
    WA --> GL
    TG --> GL
    DC --> GL
    IM --> GL
    
    GL --> SM
    SM --> RT
    RT --> A1
    RT --> A2
    RT --> A3
    
    A1 --> Tools
    A2 --> Tools
    A3 --> Tools
    
    Gateway -.loads.-> CF
    Gateway -.loads.-> CR
    Gateway -.manages.-> SE
    
    A1 -.reads.-> WK
    A2 -.reads.-> WK
    A3 -.reads.-> WK
    
    style Gateway fill:#4ecdc4,color:#fff
    style Agents fill:#ffa07a,color:#fff
    style Tools fill:#95e1d3,color:#fff
```

**Key insight:** Everything flows through the Gateway. Channels don't talk directly to agents. Agents don't connect directly to channels. The Gateway is the single source of truth.

---

## Component 1: The Gateway

The Gateway is a **single long-running Node.js process** that:
- Owns all channel connections (WhatsApp, Telegram, Discord, etc.)
- Listens for incoming messages
- Routes messages to the appropriate agent
- Manages session state and history
- Exposes a WebSocket server for the Control UI, CLI, and nodes

### Where it runs

```bash
# As a background service (recommended)
systemctl --user status openclaw   # Linux
launchctl list | grep openclaw     # macOS

# Or manually in foreground
openclaw gateway --port 18789 --verbose
```

**Default ports:**
- **18789**: WebSocket server (gateway RPC + Control UI)
- **18793**: Canvas HTTP server (for node WebViews)

### What it owns

| Resource | Location | Purpose |
|:---------|:---------|:--------|
| **Config** | `~/.openclaw/openclaw.json` | All settings, channel tokens, agent config |
| **Credentials** | `~/.openclaw/credentials/` | WhatsApp auth, Telegram tokens, OAuth |
| **Sessions** | `~/.openclaw/agents/<agentId>/sessions/` | Conversation history and metadata |
| **Logs** | `/tmp/openclaw/` or `~/.openclaw/logs/` | Gateway logs, debug output |

> **Warning:** If the Gateway stops, all channels stop. No messages are processed until it restarts.

### Gateway lifecycle

```mermaid
%%{init: {'theme': 'dark'}}%%
stateDiagram-v2
    [*] --> Starting
    Starting --> LoadConfig: Read openclaw.json
    LoadConfig --> InitChannels: Set up WhatsApp/Telegram/Discord
    InitChannels --> StartWebSocket: Bind :18789
    StartWebSocket --> Ready: All systems go
    Ready --> ProcessMessage: Incoming message
    ProcessMessage --> RouteAgent: Determine agent
    RouteAgent --> LoadSession: Get history
    LoadSession --> CallModel: Send to AI
    CallModel --> ToolExecution: Agent uses tools
    ToolExecution --> SendReply: Generate response
    SendReply --> Ready: Back to listening
    Ready --> Shutdown: SIGTERM/SIGINT
    Shutdown --> Cleanup: Close channels
    Cleanup --> [*]
```

**Common operations:**
```bash
# Check if gateway is running
openclaw gateway status

# Restart (when config changes)
openclaw gateway restart

# View live logs
openclaw logs --follow

# Health check (ping the gateway)
openclaw health
```

---

## Component 2: Channels

Channels are **protocol adapters** that connect the Gateway to messaging platforms. Each channel implements the same interface internally, so the Gateway doesn't care whether a message came from WhatsApp or Discord — it just processes messages.

### Channel comparison

| Channel | Protocol | Auth Method | Setup Difficulty | Media Support |
|:--------|:---------|:------------|:-----------------|:--------------|
| **WhatsApp** | Baileys (Web) | QR code login | 🟡 Medium | ✅ Images, audio, docs |
| **Telegram** | Bot API | Token from @BotFather | 🟢 Easy | ✅ Images, audio, docs, stickers |
| **Discord** | Bot API | Token from Dev Portal | 🟢 Easy | ✅ Images, audio, embeds |
| **iMessage** | imsg CLI | macOS only | 🔴 Hard | ⚠️ Limited |
| **Mattermost** | Bot API + WebSocket | Plugin token | 🟡 Medium | ✅ Images, files |

### How channels work

Each channel runs **one listener** inside the Gateway process:

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    participant Platform as WhatsApp/Telegram/Discord
    participant Listener as Channel Listener
    participant Gateway as Gateway Core
    participant Agent as Agent
    
    Platform->>Listener: New message event
    Listener->>Listener: Normalize to standard format
    Listener->>Gateway: Enqueue message
    Gateway->>Gateway: Check DM policy/pairing
    Gateway->>Agent: Route to appropriate agent
    Agent->>Gateway: Response + media
    Gateway->>Listener: Format for channel
    Listener->>Platform: Send reply
```

**Standard message envelope:**
```typescript
{
  channelType: "whatsapp" | "telegram" | "discord" | ...,
  accountId: "default" | "<custom-id>",
  chatId: "+15555550123" | "telegram:123456" | "discord:987654",
  senderId: "user-identifier",
  text: "actual message content",
  media: [{ type: "image", url: "..." }],
  replyTo: "<message-id>",  // For context
  timestamp: "2026-01-31T12:00:00Z"
}
```

**Why this matters:** You can switch channels without changing your agent. Move from WhatsApp to Telegram? Same agent, different channel.

### Channel credentials storage

```
~/.openclaw/credentials/
├── whatsapp/
│   ├── default/
│   │   ├── creds.json           ← Baileys session
│   │   └── creds.json.bak       ← Backup
│   └── work-account/
│       └── creds.json
├── telegram-bot-token.txt       ← Telegram token (if using tokenFile)
└── oauth.json                   ← Legacy OAuth tokens
```

> **Tip:** Always back up `~/.openclaw/credentials/` — losing this means re-pairing WhatsApp and reconfiguring tokens.

---

## Component 3: Agents

An **agent** is the AI brain that processes messages and decides what to do. OpenClaw supports multiple agents with different personalities, workspaces, and tool access.

### Agent types

| Type | Use Case | Example Config |
|:-----|:---------|:---------------|
| **Main** | Personal assistant | Default for all DMs |
| **Support** | Customer service | Routes from specific Telegram group |
| **Work** | Professional tasks | Separate workspace, stricter sandbox |
| **Test** | Experiments | Throwaway agent for trying new prompts |

### Agent configuration

```json
{
  "agents": {
    "defaults": {
      "model": "anthropic/claude-sonnet-4-5",
      "workspace": "~/.openclaw/workspace",
      "sandbox": { "mode": "non-main" }
    },
    "list": [
      {
        "id": "main",
        "workspace": "~/.openclaw/workspace",
        "identity": { "name": "Rex", "emoji": "🦖" }
      },
      {
        "id": "support",
        "workspace": "~/.openclaw/workspace-support",
        "model": "anthropic/claude-haiku-4",
        "tools": { "profile": "messaging", "deny": ["exec"] }
      }
    ]
  }
}
```

### Agent routing

Messages are routed to agents based on:
1. **Channel routing rules** (`routing.agents`)
2. **Group-specific routing** (for group chats)
3. **Fallback to main agent** (default)

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TD
    MSG[Incoming Message]
    MSG --> CHK{Check routing rules}
    CHK -->|Explicit rule exists| RULE[Use configured agent]
    CHK -->|No rule| GROUP{Is group chat?}
    GROUP -->|Yes| GRULE{Group routing?}
    GROUP -->|No| MAIN[main agent]
    GRULE -->|Configured| GENT[Use group agent]
    GRULE -->|Not configured| MAIN
    RULE --> LOAD[Load agent]
    GENT --> LOAD
    MAIN --> LOAD
    LOAD --> EXEC[Execute]
    
    style LOAD fill:#95e1d3,color:#fff
    style EXEC fill:#4ecdc4,color:#fff
```

**Example routing:**
```json
{
  "routing": {
    "agents": {
      // WhatsApp from this number → support agent
      "whatsapp:default:dm:+15551234567": "support",
      
      // Telegram group → work agent
      "telegram:default:group:-1001234567890": "work"
    }
  }
}
```

---

## Component 4: Workspace

The **workspace** is the agent's home folder. It contains:
- Personality and behavior files
- Memory logs
- Custom skills
- Output files

### Standard workspace layout

```
~/.openclaw/workspace/
├── AGENTS.md           ← How the agent should behave
├── SOUL.md             ← Personality, tone, boundaries
├── USER.md             ← Who you are, preferences
├── IDENTITY.md         ← Agent's name and emoji
├── TOOLS.md            ← Local tool notes (editable)
├── HEARTBEAT.md        ← Optional cron checklist
├── BOOT.md             ← Optional startup ritual
├── memory/
│   ├── 2026-01-31.md   ← Today's memory log
│   ├── 2026-01-30.md   ← Yesterday's memory
│   └── ...
├── skills/             ← Workspace-specific skills
└── canvas/             ← Node UI files (optional)
```

**Why separate from config?**
- Config (`~/.openclaw/openclaw.json`) → **system settings**
- Workspace → **agent behavior and memory**

This separation lets you:
- Version control workspace in a private git repo
- Share workspaces between machines
- Keep secrets out of version control
- Back up personality/memory separately

### Workspace loading

Every time a message arrives, the agent:
1. Reads SOUL.md, AGENTS.md, USER.md, TOOLS.md
2. Loads today's and yesterday's memory logs
3. Includes these in the system prompt
4. Processes the message with this context

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    participant Gateway
    participant Agent
    participant FS as File System
    participant Model as AI Model
    
    Gateway->>Agent: New message
    Agent->>FS: Read SOUL.md
    Agent->>FS: Read AGENTS.md
    Agent->>FS: Read USER.md
    Agent->>FS: Read memory/2026-01-31.md
    Agent->>FS: Read memory/2026-01-30.md
    FS-->>Agent: File contents
    Agent->>Model: System prompt + workspace + message
    Model-->>Agent: Response
    Agent->>Gateway: Send reply
```

> **Performance note:** Workspace files are cached and only reloaded when modified. Large workspace files (>20KB) are truncated unless you raise `agents.defaults.bootstrapMaxChars`.

---

## Component 5: Sessions

A **session** is a conversation thread. It stores:
- Message history
- Tool usage logs
- Model responses
- Metadata (timestamps, token counts, etc.)

### Session keys (unique identifiers)

Format: `agent:<agentId>:<channel>:<chatType>:<chatId>`

Examples:
```
agent:main:whatsapp:dm:+15555550123
agent:main:telegram:group:-1001234567890
agent:support:discord:dm:987654321
```

### Session storage

```
~/.openclaw/agents/<agentId>/sessions/
├── <session-key>/
│   ├── metadata.json       ← Session info (created, last activity)
│   ├── messages.jsonl      ← Full transcript (JSONL format)
│   └── tool-logs/          ← Tool execution logs
```

### Session lifecycle

```mermaid
%%{init: {'theme': 'dark'}}%%
stateDiagram-v2
    [*] --> New: First message from chat
    New --> Active: Load workspace + history
    Active --> Active: Process messages
    Active --> Idle: No activity for 30 min
    Idle --> Active: New message
    Active --> Pruned: Exceeds token limit
    Pruned --> Compacted: Summarize old messages
    Compacted --> Active: Resume conversation
```

**Session limits:**
- Default context window: Model-dependent (200K tokens for Claude Sonnet 4.5)
- When limit approached: Older messages are summarized or pruned
- Tool logs: Kept separately from message history

### Direct vs group sessions

| Session Type | Behavior | Default Agent |
|:-------------|:---------|:--------------|
| **Direct (DM)** | Shares "main" session across all DMs | `main` |
| **Group** | Isolated session per group | `main` (or custom routing) |

**Why DMs share sessions:** If you message your agent from WhatsApp and Telegram, it remembers both conversations in the same context.

**Why groups are isolated:** Each group is a separate context — prevents cross-contamination of group-specific info.

---

## Component 6: Tools

Tools are **capabilities** the agent can invoke to interact with the world. They're defined as typed functions that the AI model can call.

### Core tools

| Tool | Purpose | Sandbox Impact | Risk Level |
|:-----|:--------|:---------------|:-----------|
| **browser** | Web automation, screenshots | Isolated browser instance | 🟡 Medium |
| **exec** | Run shell commands | Can access host or sandbox | 🔴 High |
| **process** | Manage background exec sessions | Same as exec | 🔴 High |
| **read** | Read file contents | Respects sandbox boundaries | 🟢 Low |
| **write** | Create/overwrite files | Respects sandbox boundaries | 🟡 Medium |
| **edit** | Precise file edits | Respects sandbox boundaries | 🟡 Medium |
| **web_search** | Brave/Perplexity API search | External API call | 🟢 Low |
| **web_fetch** | Fetch page as markdown | External HTTP | 🟢 Low |
| **message** | Send to other channels | Can spam if misused | 🟡 Medium |
| **nodes** | Control paired devices | Device-dependent | 🟡 Medium |

### Tool execution flow

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    participant Model as AI Model
    participant Agent as Agent Runtime
    participant Tool as Tool Handler
    participant Sandbox as Sandbox/Host
    
    Model->>Agent: "Call browser tool"
    Agent->>Agent: Check tool policy
    Agent->>Tool: Execute with params
    Tool->>Sandbox: Run isolated/host
    Sandbox-->>Tool: Result/error
    Tool-->>Agent: Formatted output
    Agent-->>Model: Tool result in context
    Model->>Agent: "Here's what I found..."
```

**Tool policy enforcement:**
- Global: `tools.allow` / `tools.deny`
- Per-agent: `agents.list[].tools`
- Sandbox: `sandbox.tools.allow` / `sandbox.tools.deny`
- All layers must allow a tool for it to execute

---

## Data Flow: Complete End-to-End

Let's trace a message from your phone to the AI and back:

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    autonumber
    participant You
    participant WA as WhatsApp
    participant GL as Gateway Listener
    participant GW as Gateway Core
    participant SM as Session Manager
    participant AG as Agent
    participant WS as Workspace
    participant MD as Model (Claude)
    participant TL as Tool (exec)
    
    You->>WA: "Run npm test"
    WA->>GL: messages.upsert event
    GL->>GL: Normalize message
    GL->>GW: Enqueue
    GW->>GW: Check DM policy
    GW->>SM: Get/create session
    SM-->>GW: Session history
    GW->>AG: Route to main agent
    AG->>WS: Load SOUL.md, AGENTS.md, etc.
    WS-->>AG: Workspace files
    AG->>MD: System prompt + history + message
    MD-->>AG: "I'll run that command"
    AG->>TL: exec("npm test")
    TL->>TL: Run in workspace
    TL-->>AG: Command output
    AG->>MD: Tool result
    MD-->>AG: "Tests passed! Here's the summary..."
    AG->>SM: Save to session
    AG-->>GW: Response
    GW->>GL: Format for WhatsApp
    GL->>WA: sendMessage
    WA->>You: "Tests passed! ..."
```

**Timing breakdown (typical):**
1-2: Instant (WhatsApp → Gateway)  
3-6: <100ms (routing, session load)  
7-8: <500ms (workspace load)  
9: 1-3s (model thinking)  
10-11: 1-5s (tool execution, e.g., npm test)  
12: 1-2s (model response)  
13-16: <500ms (save + send)  

**Total: ~5-10 seconds** for a message with one tool call.

---

## Configuration Hierarchy

Understanding where settings come from helps with troubleshooting:

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TD
    ENV[Environment Variables]
    JSON[~/.openclaw/openclaw.json]
    DEF[Built-in Defaults]
    
    ENV --> MERGE[Merged Config]
    JSON --> MERGE
    DEF --> MERGE
    
    MERGE --> AGENT[Agent-Specific Overrides]
    AGENT --> FINAL[Final Config]
    
    style MERGE fill:#95e1d3,color:#fff
    style FINAL fill:#4ecdc4,color:#fff
```

**Precedence (highest to lowest):**
1. **Environment variables** (e.g., `ANTHROPIC_API_KEY`)
2. **Config file** (`~/.openclaw/openclaw.json`)
3. **Agent-specific overrides** (`agents.list[]`)
4. **Built-in defaults** (hardcoded in OpenClaw)

**Example:**
- Default model: `anthropic/claude-sonnet-4-5`
- Config sets: `agents.defaults.model: "anthropic/claude-opus-4"`
- Agent override: `agents.list[0].model: "openai/gpt-5"`
- **Result:** That agent uses GPT-5, others use Opus 4

---

## Network Model

### Loopback-first (default)

Gateway binds to `127.0.0.1:18789` by default — **only accessible from the same machine**.

```
┌─────────────────────────────┐
│    Your Computer (localhost)│
│                              │
│  ┌──────────┐  ┌─────────┐  │
│  │  CLI     │→ │ Gateway │  │
│  └──────────┘  │ :18789  │  │
│  ┌──────────┐  │         │  │
│  │ Dashboard│→ │         │  │
│  └──────────┘  └─────────┘  │
│                              │
└─────────────────────────────┘
```

**Why loopback?** Security — no external access without explicit configuration.

### Remote access (Tailscale/VPN)

For remote access:

```bash
# Bind to Tailscale interface
openclaw gateway --bind tailnet --token <your-token>
```

```
┌──────────────┐           ┌──────────────┐
│ Your Phone   │           │ VPS/Server   │
│              │           │              │
│  WhatsApp ──────────────────→ Gateway   │
│              │  Tailnet  │   :18789     │
│  Dashboard ──────────────────→          │
└──────────────┘           └──────────────┘
```

> **Security note:** Always use a gateway token (`gateway.auth.token`) for non-loopback binds. See Course 2 for hardening.

---

## File System Map (Where Everything Lives)

```
~/.openclaw/                        ← Main OpenClaw directory
├── openclaw.json                   ← Config file (JSON5)
├── credentials/                    ← Channel auth & secrets
│   ├── whatsapp/
│   │   └── default/
│   │       └── creds.json          ← WhatsApp session
│   ├── oauth.json                  ← Legacy OAuth tokens
│   └── telegram-bot-token.txt      ← Telegram token (if tokenFile)
├── agents/
│   ├── main/
│   │   ├── sessions/               ← Conversation transcripts
│   │   │   ├── agent:main:whatsapp:dm:+15555550123/
│   │   │   │   ├── metadata.json
│   │   │   │   └── messages.jsonl
│   │   └── agent/
│   │       └── auth-profiles.json  ← Per-agent API keys/OAuth
│   └── support/
│       └── sessions/
├── workspace/                      ← Default agent workspace
│   ├── AGENTS.md
│   ├── SOUL.md
│   ├── USER.md
│   ├── IDENTITY.md
│   ├── TOOLS.md
│   ├── memory/
│   │   └── 2026-01-31.md
│   └── skills/
├── skills/                         ← Managed skills (global)
└── logs/                           ← Gateway logs (if not /tmp)

/tmp/openclaw/                      ← Temporary files
└── gateway.log                     ← Live gateway log
```

**What to back up:**
- ✅ `~/.openclaw/workspace` (private git repo recommended)
- ✅ `~/.openclaw/openclaw.json` (encrypted backup)
- ✅ `~/.openclaw/credentials` (encrypted backup)
- ⚠️ `~/.openclaw/agents/*/sessions/` (if you want conversation history)
- ❌ `/tmp/openclaw/` (ephemeral, recreated)

---

## 🔬 Hands-On Exercise

Let's verify your understanding of the architecture:

```bash
# 1. Check if the Gateway is running
openclaw gateway status

# 2. View the config file
cat ~/.openclaw/openclaw.json

# 3. List credentials directory
ls -la ~/.openclaw/credentials/

# 4. Check workspace location
openclaw config get | grep workspace

# 5. List active sessions
ls ~/.openclaw/agents/main/sessions/

# 6. View gateway logs
tail -f /tmp/openclaw/gateway.log
```

**Expected observations:**
- Gateway should be running (or you'll see "not running")
- Config shows your settings in JSON5 format
- Credentials directory contains channel auth files
- Workspace path is `~/.openclaw/workspace` by default
- Sessions directory lists ongoing/past conversations
- Logs show live Gateway activity

---

## Key Takeaways

- [ ] OpenClaw is **gateway-centric** — everything flows through one process
- [ ] **Channels** normalize messages from different platforms
- [ ] **Agents** are the AI brains with personality and workspace
- [ ] **Sessions** store conversation history per chat
- [ ] **Workspace** contains personality files and memory
- [ ] **Tools** let agents interact with the real world
- [ ] Config lives in `~/.openclaw/openclaw.json`, workspace in `~/.openclaw/workspace`
- [ ] Gateway binds to localhost by default for security

---

**Next:** We'll quiz you on these concepts, then move to installation!

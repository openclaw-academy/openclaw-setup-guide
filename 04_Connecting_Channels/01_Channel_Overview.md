# Channel Overview — How Chat Routing Works

Channels are how you talk to your OpenClaw agent. Each channel connects through the Gateway, and you can run multiple channels simultaneously. Let's understand how routing works before we set them up.

## Supported Channels

OpenClaw supports a wide range of messaging platforms:

| Channel | Integration | DMs | Groups | Media | Reactions |
|:--------|:-----------|:---:|:------:|:-----:|:---------:|
| **WhatsApp** | Baileys (web) | ✅ | ✅ | ✅ | ✅ |
| **Telegram** | grammY (bot) | ✅ | ✅ | ✅ | ✅ |
| **Discord** | Bot API | ✅ | ✅ | ✅ | ✅ |
| **Slack** | Socket Mode | ✅ | ✅ | ✅ | ✅ |
| **Signal** | signal-cli | ✅ | ✅ | ✅ | ✅ |
| **iMessage** | imsg / BlueBubbles | ✅ | ✅ | ✅ | ✅ |
| **Google Chat** | Chat API | ✅ | ✅ | ✅ | ✅ |
| **MS Teams** | Bot Framework | ✅ | ✅ | ✅ | ✅ |
| **WebChat** | Built-in | ✅ | — | ✅ | — |

Plus community plugins for Mattermost, LINE, Matrix, Nostr, Twitch, Tlon, and Zalo.

> **Tip:** Start with the **Control UI** (web chat) for testing, then add **Telegram** (easiest real channel) or **WhatsApp** (most popular).

## How Message Routing Works

When a message arrives, OpenClaw routes it through several layers:

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TD
    A["📱 Incoming message"] --> B{"Channel auth?"}
    B -->|"❌ Not allowed"| C["Ignored"]
    B -->|"✅ Allowed"| D{"DM or Group?"}
    
    D -->|"DM"| E{"DM policy?"}
    E -->|"pairing"| F["Send code / check approval"]
    E -->|"allowlist"| G{"In allowFrom?"}
    E -->|"open"| H["Accept"]
    
    D -->|"Group"| I{"Group policy?"}
    I -->|"allowlist"| J{"Group in allowlist?"}
    I -->|"open"| K{"Mention required?"}
    
    G -->|"✅"| L["Route to agent"]
    F -->|"✅ Approved"| L
    H --> L
    J -->|"✅"| K
    K -->|"✅ Mentioned"| L
    
    L --> M{"Which agent?<br/>(bindings)"}
    M --> N["Agent processes message"]
    
    style C fill:#ef4444,color:#fff
    style L fill:#22c55e,color:#fff
    style N fill:#6366f1,color:#fff
```

## Multi-Channel, Multi-Agent Routing

With bindings, you can route different channels to different agents:

```json
{
  agents: {
    list: [
      { id: "personal", workspace: "~/.openclaw/workspace-personal" },
      { id: "work", workspace: "~/.openclaw/workspace-work" }
    ]
  },
  bindings: [
    { agentId: "personal", match: { channel: "whatsapp", accountId: "personal" } },
    { agentId: "work", match: { channel: "slack" } }
  ]
}
```

This setup routes WhatsApp messages to your personal agent and Slack messages to your work agent — completely separate workspaces, memory, and personalities.

## Channel Defaults

Some settings apply across all channels unless overridden:

```json
{
  channels: {
    defaults: {
      groupPolicy: "allowlist"  // Default for all channels
    }
  }
}
```

## Message Prefixes and Acknowledgments

Configure how the bot identifies its messages:

```json
{
  messages: {
    responsePrefix: "auto",        // Prefix on all replies
    ackReaction: "👀",             // React to incoming messages
    ackReactionScope: "group-mentions"  // When to react
  }
}
```

> **Tip:** Set `responsePrefix: "auto"` to use your agent's name (from `identity.name`). Or use template variables: `"[{model} | think:{thinkingLevel}]"` shows which model and thinking level is being used.

## Key Takeaways

Before setting up individual channels, remember:

1. **All channels go through the Gateway** — one process handles everything
2. **DM and group policies are separate** — configure both
3. **Mention gating prevents noise** — bots only respond when @mentioned in groups
4. **Bindings route to agents** — you can have different agents for different channels
5. **Start with the Control UI** — verify your setup works before adding channels

---

*Next: WhatsApp and Telegram Setup →*

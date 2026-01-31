# Authentication and Access Control

OpenClaw has two layers of authentication: **Gateway auth** (who can connect to the Gateway process) and **Channel auth** (who can message your bot). Understanding both is essential for a safe setup.

## Gateway Authentication

The Gateway requires authentication for all WebSocket connections. This is configured in `gateway.auth`:

```json
{
  gateway: {
    auth: {
      mode: "token",
      token: "your-secret-gateway-token"
    }
  }
}
```

> **Important:** The onboarding wizard generates a gateway token by default — even for loopback connections. This is intentional. Without a token, any local process can connect to your Gateway.

### How Token Auth Works

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    participant C as Client
    participant G as Gateway
    
    C->>G: connect (with token)
    
    alt Token matches
        G->>C: ✅ Connection accepted
    else Token missing/wrong
        G->>C: ❌ Connection refused + socket closed
    end
```

Every client — CLI, macOS app, Control UI, automation scripts — must include the token in its `connect` frame.

### Setting the Gateway Token

The recommended approach is an environment variable:

```bash
# In ~/.openclaw/.env
OPENCLAW_GATEWAY_TOKEN=your-secret-token-here
```

Then reference it in config:

```json
{
  gateway: {
    auth: {
      token: "${OPENCLAW_GATEWAY_TOKEN}"
    }
  }
}
```

To generate a secure token:

```bash
openclaw doctor --generate-gateway-token
```

## Channel Authentication (DM Policies)

Each channel has its own DM policy that controls who can message your bot:

```json
{
  channels: {
    whatsapp: {
      dmPolicy: "pairing",
      allowFrom: ["+15555550123", "+447700900123"]
    },
    telegram: {
      dmPolicy: "allowlist",
      allowFrom: ["tg:123456789"]
    }
  }
}
```

### DM Policy Options

| Policy | Behavior | When to Use |
|:-------|:---------|:------------|
| `pairing` | Unknown senders get a code; owner must approve | **Default.** Best for personal use. |
| `allowlist` | Only numbers in `allowFrom` can message | When you know exactly who should have access |
| `open` | Anyone can message (requires `allowFrom: ["*"]`) | Public bots only — use with extreme caution |
| `disabled` | All DMs blocked | When you only want group interactions |

> **Warning:** Never use `dmPolicy: "open"` for a personal agent. An open policy means anyone who knows your bot's number/username can trigger agent actions — including reading files, running commands, and sending messages.

### Pairing Workflow

When using the `pairing` policy:

1. Unknown sender messages your bot
2. Bot sends back a short pairing code (e.g., `ABC123`)
3. You approve via CLI:

```bash
# List pending pairing requests
openclaw pairing list whatsapp

# Approve a specific code
openclaw pairing approve whatsapp ABC123
```

Pairing codes expire after 1 hour. A maximum of 3 pending requests per channel are kept.

## Group Chat Security

Groups have their own controls, separate from DM policies:

```json
{
  channels: {
    whatsapp: {
      groupPolicy: "allowlist",              // allowlist | open | disabled
      groups: {
        "*": { requireMention: true },       // Default: must @mention the bot
        "120363424139197402@g.us": {          // Specific group override
          requireMention: false,
          allowFrom: ["+15555550123"]
        }
      }
    }
  }
}
```

### Group Policy Options

| Policy | Behavior |
|:-------|:---------|
| `allowlist` | Only configured groups accepted (default) |
| `open` | All groups accepted, mention-gating still applies |
| `disabled` | Block all group messages |

> **Tip:** Even with `groupPolicy: "open"`, the bot only responds when @mentioned (if `requireMention: true`). This prevents the bot from responding to every message in every group.

## Mention Gating

Control when your agent responds in groups:

```json
{
  agents: {
    list: [{
      id: "main",
      groupChat: {
        mentionPatterns: ["@mybot", "hey bot"]
      }
    }]
  }
}
```

The agent responds to group messages only when:
1. It's @mentioned natively (WhatsApp tap-to-mention, Telegram @bot), OR
2. The message matches one of your `mentionPatterns` (regex)

## Elevated Exec (Host Commands)

Elevated mode allows the agent to run shell commands on the host (bypassing sandbox). This requires explicit allowlisting:

```json
{
  tools: {
    elevated: {
      enabled: true,
      allowFrom: {
        whatsapp: ["+15555550123"],
        telegram: ["tg:123456789"]
      }
    }
  }
}
```

> **Danger:** Elevated exec gives the agent full shell access as your user. Only allow this for your own phone number/account. Never allow it for group chats or shared accounts.

## Recommended Starting Configuration

Here's a safe starting config that balances usability with security:

```json
{
  gateway: {
    auth: { token: "${OPENCLAW_GATEWAY_TOKEN}" }
  },
  agents: {
    defaults: {
      workspace: "~/.openclaw/workspace",
      model: { primary: "anthropic/claude-sonnet-4-5" }
    }
  },
  channels: {
    whatsapp: {
      dmPolicy: "pairing",
      allowFrom: ["+15555550123"],  // Your phone number
      groups: { "*": { requireMention: true } }
    }
  },
  tools: {
    elevated: {
      enabled: true,
      allowFrom: {
        whatsapp: ["+15555550123"]  // Your phone number only
      }
    }
  }
}
```

This config:
- ✅ Requires a token for Gateway connections
- ✅ Uses pairing for unknown DMs
- ✅ Restricts WhatsApp to your number
- ✅ Requires @mention in groups
- ✅ Limits elevated exec to your number only

---

*Next: Knowledge Check →*

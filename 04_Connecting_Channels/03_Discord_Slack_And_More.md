# Discord, Slack, and Other Channels

Beyond WhatsApp and Telegram, OpenClaw supports Discord, Slack, Signal, iMessage, Google Chat, MS Teams, and more. Let's cover the most popular ones.

## Discord Setup

Discord requires creating a bot application and inviting it to your server.

### Step 1: Create a Discord Application

1. Go to [discord.com/developers/applications](https://discord.com/developers/applications)
2. Click **New Application**, name it
3. Go to **Bot** → **Reset Token** → Copy the token
4. Under **Privileged Gateway Intents**, enable:
   - **Message Content Intent** ✅
   - **Server Members Intent** ✅

### Step 2: Invite the Bot to Your Server

1. Go to **OAuth2 → URL Generator**
2. Select scopes: `bot`, `applications.commands`
3. Select permissions: `Send Messages`, `Read Message History`, `Add Reactions`, `Manage Messages` (and others as needed)
4. Copy the generated URL and open it to invite the bot

### Step 3: Configure Discord

```json5
{
  channels: {
    discord: {
      token: "your-bot-token",
      dm: {
        enabled: true,
        policy: "pairing",
        allowFrom: ["123456789012345678"]  // Your Discord user ID
      },
      guilds: {
        "987654321098765432": {              // Your server ID
          requireMention: false,
          channels: {
            general: { allow: true },
            help: {
              allow: true,
              requireMention: true,
              systemPrompt: "Short answers only."
            }
          }
        }
      }
    }
  }
}
```

Or use an environment variable:
```bash
DISCORD_BOT_TOKEN=your-bot-token
```

> **Tip:** To get Discord IDs, enable **Developer Mode** in Discord settings (User Settings → Advanced → Developer Mode). Then right-click users/channels/servers to copy IDs.

### Discord-Specific Features

- **Per-channel settings**: Different behavior per channel (system prompts, mention gating, skills)
- **Thread support**: `channels.discord.thread.historyScope` controls thread isolation
- **Reactions**: `reactionNotifications: "own"` notifies on reactions to bot messages
- **Action gates**: Fine-grained control over what the bot can do (react, pin, manage roles, etc.)

---

## Slack Setup

Slack uses Socket Mode, which requires both a **bot token** and an **app token**.

### Step 1: Create a Slack App

1. Go to [api.slack.com/apps](https://api.slack.com/apps)
2. Click **Create New App** → **From Scratch**
3. Under **Socket Mode**, enable it and create an app-level token (scope: `connections:write`)
4. Under **OAuth & Permissions**, add bot scopes:
   - `chat:write`, `channels:history`, `groups:history`, `im:history`, `reactions:read`, `reactions:write`
5. Install the app to your workspace and copy the **Bot User OAuth Token**

### Step 2: Configure Slack

```json5
{
  channels: {
    slack: {
      botToken: "xoxb-...",
      appToken: "xapp-...",
      dm: {
        enabled: true,
        policy: "pairing",
        allowFrom: ["U123456789"]  // Your Slack user ID
      },
      channels: {
        "#general": { allow: true, requireMention: true }
      }
    }
  }
}
```

Or use environment variables:
```bash
SLACK_BOT_TOKEN=xoxb-...
SLACK_APP_TOKEN=xapp-...
```

---

## Signal Setup

Signal uses `signal-cli` for integration:

```json5
{
  channels: {
    signal: {
      dmPolicy: "pairing",
      allowFrom: ["+15555550123"],
      reactionNotifications: "own",
      historyLimit: 50
    }
  }
}
```

> **Important:** Signal requires `signal-cli` installed and registered. See the [Signal docs](/channels/signal) for setup.

---

## iMessage (macOS Only)

Two options for iMessage:

### Option A: BlueBubbles (Recommended)

BlueBubbles runs a macOS server and provides a REST API:

```json5
{
  channels: {
    bluebubbles: {
      baseUrl: "http://localhost:1234",
      password: "your-bb-password"
    }
  }
}
```

### Option B: imsg CLI (Legacy)

```json5
{
  channels: {
    imessage: {
      enabled: true,
      dmPolicy: "pairing",
      allowFrom: ["+15555550123"],
      includeAttachments: false
    }
  }
}
```

Requires Full Disk Access to the Messages database.

---

## Google Chat

Google Chat uses a service account and HTTP webhooks:

```json5
{
  channels: {
    googlechat: {
      enabled: true,
      serviceAccountFile: "/path/to/service-account.json",
      webhookPath: "/googlechat",
      dm: { enabled: true, policy: "pairing" },
      groups: {
        "spaces/AAAA": { allow: true, requireMention: true }
      }
    }
  }
}
```

---

## Running Multiple Channels

You can run all channels simultaneously. Each channel has independent auth and policies:

```json5
{
  channels: {
    whatsapp: {
      allowFrom: ["+15555550123"],
      groups: { "*": { requireMention: true } }
    },
    telegram: {
      botToken: "123456:ABC...",
      allowFrom: ["tg:789"],
      groups: { "*": { requireMention: true } }
    },
    discord: {
      token: "discord-bot-token",
      guilds: { "server-id": { channels: { general: { allow: true } } } }
    }
  }
}
```

> **Key:** All channels share the same agent and session system by default. A conversation on WhatsApp and Telegram from the same DM session scope will share context. Use `session.dmScope: "per-channel-peer"` to isolate them.

## Cross-Channel Identity

If the same person messages you on multiple platforms, you can link their identities:

```json5
{
  session: {
    dmScope: "per-peer",
    identityLinks: {
      alice: ["telegram:123456789", "discord:987654321012345678"]
    }
  }
}
```

Now Alice shares the same session whether she messages via Telegram or Discord.

---

*Next: Knowledge Check →*

# Understanding the Config File

OpenClaw's config lives at `~/.openclaw/openclaw.json`. It's a JSON5 file (comments and trailing commas allowed), and it controls everything — channels, models, security, sessions, tools, and more.

> **Key:** If the config file is missing, OpenClaw uses safe defaults. You usually only need a config to restrict who can talk to the bot, set your workspace, and customise behavior.

## The Minimal Config

Here's the smallest useful config:

```json5
{
  agents: { defaults: { workspace: "~/.openclaw/workspace" } },
  channels: { whatsapp: { allowFrom: ["+15555550123"] } }
}
```

That's it. Two lines that set your workspace and restrict WhatsApp DMs to your phone number.

## Config Structure Overview

The config is organised into top-level sections:

```json5
{
  // Where the Gateway listens
  gateway: { port: 18789, bind: "loopback" },

  // Agent defaults and multi-agent configuration
  agents: {
    defaults: { /* model, workspace, sandbox, heartbeat */ },
    list: [ /* per-agent overrides */ ]
  },

  // Channel connections
  channels: {
    whatsapp: { /* WhatsApp config */ },
    telegram: { /* Telegram config */ },
    discord: { /* Discord config */ },
    slack: { /* Slack config */ }
  },

  // Session behavior
  session: { /* reset policies, scoping */ },

  // Message handling
  messages: { /* prefixes, queuing, TTS */ },

  // Tool configuration
  tools: { /* allow/deny, elevated, web search */ },

  // Model providers
  models: { /* custom providers, base URLs */ },

  // Route messages to agents
  bindings: [ /* channel → agent routing */ ],

  // Skills configuration
  skills: { /* bundled, installed, per-skill overrides */ },

  // Environment variables
  env: { /* inline env vars */ }
}
```

> **Important:** OpenClaw uses **strict config validation**. Unknown keys, typos, or wrong types cause the Gateway to **refuse to start**. This is a safety feature — it prevents silent misconfigurations. Run `openclaw doctor` to diagnose issues.

## Environment Variables and .env Files

OpenClaw reads environment variables from multiple sources (in order):

1. **Process environment** (shell, launchd, systemd)
2. **`.env` file** in the current working directory
3. **`~/.openclaw/.env`** (global fallback)

Neither `.env` file overrides existing environment variables.

You can also define environment variables inline in config:

```json5
{
  env: {
    BRAVE_API_KEY: "BSA...",
    vars: {
      GROQ_API_KEY: "gsk-..."
    }
  }
}
```

### Env Var Substitution in Config

Reference environment variables in any config string value using `${VAR_NAME}`:

```json5
{
  gateway: {
    auth: {
      token: "${OPENCLAW_GATEWAY_TOKEN}"
    }
  }
}
```

> **Tip:** Only uppercase env var names are matched: `[A-Z_][A-Z0-9_]*`. Missing or empty vars throw an error at config load. Escape with `$${VAR}` to output a literal `${VAR}`.

## Config Includes (Split Files)

For large configurations, split into multiple files:

```json5
// ~/.openclaw/openclaw.json
{
  gateway: { port: 18789 },
  agents: { "$include": "./agents.json5" },
  channels: { "$include": "./channels.json5" }
}
```

```json5
// ~/.openclaw/agents.json5
{
  defaults: { workspace: "~/.openclaw/workspace" },
  list: [{ id: "main" }]
}
```

Includes can nest up to 10 levels deep. Paths are relative to the including file.

## Applying Config Changes

There are several ways to update your config:

### Manual Edit

Edit `~/.openclaw/openclaw.json` directly, then restart:

```bash
openclaw gateway restart
```

### CLI Config Tool

```bash
# View current config
openclaw config get

# Set a specific value
openclaw config set channels.whatsapp.allowFrom '["+15555550123"]'
```

### Config Patch (API)

For programmatic updates that don't clobber other settings:

```bash
openclaw gateway call config.patch --params '{
  "raw": "{ channels: { telegram: { enabled: true } } }",
  "baseHash": "<hash-from-config.get>"
}'
```

> **Warning:** `config.apply` replaces the **entire config**. For partial updates, always use `config.patch` or manual edits. Keep backups of your config file.

## Validating Your Config

Before restarting, check your config is valid:

```bash
openclaw doctor
```

If there are issues:

```bash
# See what doctor wants to fix
openclaw doctor

# Apply fixes
openclaw doctor --fix
```

## Key Config Patterns You'll Use

Here are the most common things you'll configure (we'll cover each in detail):

| What | Config Key | Example |
|:-----|:-----------|:--------|
| AI model | `agents.defaults.model.primary` | `"anthropic/claude-sonnet-4-5"` |
| Workspace | `agents.defaults.workspace` | `"~/.openclaw/workspace"` |
| WhatsApp allowlist | `channels.whatsapp.allowFrom` | `["+15555550123"]` |
| Gateway auth | `gateway.auth.token` | `"your-secret-token"` |
| Heartbeat interval | `agents.defaults.heartbeat.every` | `"30m"` |
| Session reset | `session.reset.mode` | `"daily"` |
| Web search | `tools.web.search.apiKey` | `"BSA..."` |

---

*Next: Model Providers →*

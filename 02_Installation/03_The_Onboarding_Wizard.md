# The Onboarding Wizard

The fastest path from "installed" to "first message" is the onboarding wizard. It walks you through every critical decision and writes the config for you.

## Running the Wizard

```bash
openclaw onboard --install-daemon
```

The `--install-daemon` flag also sets up OpenClaw as a background service (launchd on macOS, systemd on Linux) so it starts automatically on boot.

> **Tip:** If you just want to configure without installing the daemon: `openclaw onboard` (no flag). You can add the daemon later with `openclaw service install`.

## What the Wizard Configures

The wizard walks through these steps in order:

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TD
    A["1️⃣ Gateway Mode<br/>Local or Remote?"] --> B["2️⃣ Authentication<br/>API keys or OAuth"]
    B --> C["3️⃣ Model Provider<br/>Anthropic, OpenAI, etc."]
    C --> D["4️⃣ Chat Channels<br/>WhatsApp, Telegram, etc."]
    D --> E["5️⃣ Pairing & Security<br/>Who can message?"]
    E --> F["6️⃣ Workspace Bootstrap<br/>Create workspace files"]
    F --> G["7️⃣ Daemon Install<br/>Background service"]
    G --> H["✅ Ready!"]
    
    style H fill:#22c55e,color:#fff
```

### Step 1: Gateway Mode

- **Local (this machine)** — The Gateway runs here. Choose this for personal use.
- **Remote** — The Gateway runs on another machine. You'll need SSH or Tailscale access to that machine.

### Step 2: Authentication

The wizard asks how you want to authenticate with AI model providers:

- **API Key** (recommended) — Paste your Anthropic, OpenAI, or other API key directly
- **OAuth** — For Anthropic Claude Pro/Max subscribers (browser-based login flow)

> **Important:** The wizard generates a **Gateway token** by default — even for local connections. This token is required for WebSocket clients to connect. It's stored in `gateway.auth.token` in your config.

### Step 3: Model Provider

Choose your primary AI model. The wizard stores credentials in `~/.openclaw/agents/<agentId>/agent/auth-profiles.json`.

### Step 4: Chat Channels

The wizard can set up:
- **WhatsApp** — Shows a QR code for linking
- **Telegram** — Asks for your bot token (from @BotFather)
- **Discord** — Asks for your bot token
- Other channels can be added later manually

### Step 5: Pairing & Security

The wizard configures who can message your bot:
- Sets `channels.whatsapp.allowFrom` with your phone number
- Configures DM pairing policies
- Sets group chat defaults

### Step 6: Workspace Bootstrap

Creates `~/.openclaw/workspace/` with template files:
- `AGENTS.md`, `SOUL.md`, `USER.md`, `IDENTITY.md`, `TOOLS.md`, `BOOTSTRAP.md`

### Step 7: Daemon Install

Installs OpenClaw as a background service:
- **macOS**: launchd plist
- **Linux**: systemd user service

> **Tip:** On Linux, the wizard tries to enable lingering (`sudo loginctl enable-linger $USER`) so the service keeps running after you log out. If it fails, run it manually.

## After the Wizard: Verify

Run these three commands to confirm everything is working:

```bash
# Is the Gateway running?
openclaw gateway status

# Is everything healthy?
openclaw health

# Full security check
openclaw security audit --deep
```

Expected output from `openclaw gateway status`:

```
Gateway: running (pid 12345)
Port: 18789
Uptime: 2m
Channels: whatsapp (connected), telegram (connected)
```

## Starting the Gateway Manually

If you didn't install the daemon, or want to run in the foreground for debugging:

```bash
openclaw gateway --port 18789 --verbose
```

The `--verbose` flag shows detailed logs — useful for troubleshooting connection issues.

## The Control UI — Your First Chat

Even without any channel setup, you can chat with your agent immediately via the built-in web UI:

1. Open your browser
2. Navigate to `http://127.0.0.1:18789/`
3. If you have a gateway token configured, paste it in the settings

That's it. You're now talking to your OpenClaw agent.

> **Key:** The Control UI is the fastest way to verify your setup works. Use it to test before adding WhatsApp/Telegram. If the Control UI works but a channel doesn't, the problem is channel-specific — not a core OpenClaw issue.

## Quickstart: Zero to First Message

If you want the absolute fastest path:

```bash
# Install
curl -fsSL https://openclaw.bot/install.sh | bash

# Onboard (follow prompts)
openclaw onboard --install-daemon

# Verify
openclaw status

# Chat via web UI
openclaw dashboard
```

`openclaw dashboard` opens the Control UI in your default browser. Your agent is now running.

## The Bootstrap Ritual

The first time your agent runs, it encounters `BOOTSTRAP.md` in the workspace. This triggers a short Q&A ritual where the agent asks:

1. **Your name** — What should it call you?
2. **Its name** — What do you want to call the agent?
3. **Its vibe** — Formal? Casual? Snarky? What feels right?
4. **Its emoji** — Every agent needs a signature.

The agent writes the answers to `IDENTITY.md`, `USER.md`, and `SOUL.md`, then deletes `BOOTSTRAP.md` so it only runs once.

> **Tip:** Don't overthink the bootstrap. You can always edit `SOUL.md` and `IDENTITY.md` later. The ritual is just a friendly starting point.

---

*Next: Knowledge Check →*

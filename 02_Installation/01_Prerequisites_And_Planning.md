# Prerequisites and Planning

Before you install OpenClaw, let's make sure your machine is ready and you understand your options. A few minutes of planning saves hours of troubleshooting.

## System Requirements

OpenClaw has one hard requirement: **Node.js 22 or higher**.

| Platform | Status | Notes |
|:---------|:-------|:------|
| **macOS** | ✅ Full support | Intel and Apple Silicon. Native menu bar app available. |
| **Linux** | ✅ Full support | Ubuntu, Debian, and most distros. Systemd integration. |
| **Windows** | ⚠️ WSL2 only | Native Windows is untested. Install WSL2 (Ubuntu), then follow Linux steps. |
| **Docker** | ✅ Supported | For containerised deployments. |
| **Raspberry Pi** | ✅ Supported | ARM64; great for always-on setups. |

> **Warning:** If you're on Windows, stop here and install WSL2 first. Open PowerShell as admin and run: `wsl --install`. Reboot, then continue with the Linux instructions inside WSL. Native Windows is not recommended.

## What You'll Need

### Required

- **Node.js 22+** — The installer handles this on macOS (via Homebrew) and Linux (via NodeSource)
- **An AI model provider account** — At least one of:
  - Anthropic API key (Claude) — recommended
  - OpenAI API key (GPT)
  - Google AI / Gemini API key
  - OpenRouter account (access to many models)
  - Or any OpenAI-compatible endpoint

### Recommended

- **Brave Search API key** — For web search capabilities. Free tier available at [brave.com/search/api](https://brave.com/search/api/)
- **Git** — For workspace backup and version control
- **A chat app** — WhatsApp, Telegram, Discord, or Slack for messaging

### Optional

- **Docker** — For sandboxed execution (security feature)
- **pnpm** — If building from source

## Choosing Your Setup

Before installing, decide how you want to run OpenClaw:

### Where Will the Gateway Run?

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TD
    A["Where will you run the Gateway?"]
    
    A --> B["🖥️ Your personal machine<br/>(Mac/Linux)"]
    A --> C["☁️ Remote server<br/>(VPS/cloud)"]
    A --> D["🐳 Docker container"]
    
    B --> B1["✅ Easiest setup<br/>⚠️ Only works when machine is on"]
    C --> C1["✅ Always-on<br/>⚠️ Need SSH/Tailscale for setup"]
    D --> D1["✅ Isolated<br/>⚠️ More complex config"]
    
    style B1 fill:#22c55e,color:#fff
    style C1 fill:#3b82f6,color:#fff
    style D1 fill:#a855f7,color:#fff
```

**For this course, we recommend starting on your personal machine.** You can always migrate to a server later.

### Which AI Model Provider?

You need at least one model provider. Here's a quick comparison:

| Provider | Model | Best For | Approximate Cost |
|:---------|:------|:---------|:-----------------|
| **Anthropic** | Claude Opus/Sonnet | Best all-round agent intelligence | $15/$3 per M tokens |
| **OpenAI** | GPT-5 / GPT-4o | Tool calling, broad compatibility | Varies by model |
| **Google** | Gemini Pro/Flash | Cost-effective, good for media | Often has free tier |
| **OpenRouter** | Many models | Flexibility, free tiers available | Varies |

> **Tip:** You can configure multiple providers and set up failover chains. If Anthropic is down, OpenClaw can automatically fall back to OpenAI or another provider. We'll configure this in Module 3.

### Which Chat Channel?

Pick your primary channel based on ease of setup:

| Channel | Setup Difficulty | Notes |
|:--------|:----------------|:------|
| **WebChat (Control UI)** | ⭐ None | Built in, works immediately. Open `http://127.0.0.1:18789/` |
| **Telegram** | ⭐⭐ Easy | Create a bot via BotFather, paste the token |
| **WhatsApp** | ⭐⭐⭐ Medium | QR code pairing, linked device slot |
| **Discord** | ⭐⭐⭐ Medium | Create bot app, set permissions, invite to server |
| **Slack** | ⭐⭐⭐⭐ Complex | Socket mode app, multiple tokens needed |

> **Tip:** Start with the **Control UI** (web chat). It works with zero channel configuration. Add WhatsApp/Telegram later once you've verified everything works.

## Pre-Installation Checklist

Before proceeding to installation, confirm:

- [ ] You have a machine running macOS, Linux, or Windows with WSL2
- [ ] You have (or can create) an API key for at least one model provider
- [ ] You've decided where to run the Gateway (local machine recommended for first setup)
- [ ] You have a stable internet connection for installation and model API calls

## A Note on Security

OpenClaw runs with your user permissions. That means it can:

- Read and write any file you can access
- Execute any shell command you can run
- Access any network resource available to your machine
- Send messages on connected chat platforms

> **Danger:** This is not a toy. A misconfigured OpenClaw installation can leak your files, expose credentials, or send messages on your behalf. This course teaches you to set it up correctly. Course 2 (Security Hardening) goes deep on locking things down.

The good news: OpenClaw's defaults are conservative. Pairing is required for DMs, strict config validation prevents typos from causing harm, and the onboarding wizard guides you through the critical decisions.

---

*Next: Installing OpenClaw →*

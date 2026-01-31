# Installing OpenClaw

You've verified your system meets the requirements. Now let's install OpenClaw and get it running. This lesson covers the **recommended installation method** (the installer script), plus alternatives for different use cases.

> **Recommended for 95% of users:** Use the installer script. It's the fastest, handles the service setup, and runs onboarding automatically.

---

## Installation Method Overview

| Method | Best For | Difficulty | Time |
|:-------|:---------|:-----------|:-----|
| **Installer Script** | Most users | 🟢 Easy | 5-10 min |
| **Global npm install** | Manual control | 🟡 Medium | 10-15 min |
| **Docker** | Containerized setups | 🟡 Medium | 15-20 min |
| **From Source** | Contributors/developers | 🔴 Hard | 20-30 min |

**This lesson focuses on the installer script** (recommended). Alternative methods are covered at the end.

---

## Method 1: Installer Script (Recommended)

The installer script:
- Installs OpenClaw globally via npm
- Runs the onboarding wizard
- Sets up the background service (systemd/launchd)
- Generates a gateway token
- Creates the workspace

### Step 1: Run the Installer

**macOS / Linux:**
```bash
curl -fsSL https://openclaw.bot/install.sh | bash
```

**Windows (PowerShell, inside WSL2):**
```powershell
# First, enter WSL2
wsl

# Then run the Linux command
curl -fsSL https://openclaw.bot/install.sh | bash
```

### What Happens During Installation

```mermaid
%%{init: {'theme': 'dark'}}%%
sequenceDiagram
    participant You
    participant Script as Installer Script
    participant npm
    participant Onboard as Onboarding Wizard
    participant Service as System Service
    
    You->>Script: curl | bash
    Script->>Script: Check Node version
    Script->>npm: npm install -g openclaw@latest
    npm-->>Script: Installation complete
    Script->>Onboard: openclaw onboard --install-daemon
    Onboard->>You: Prompt for choices
    You->>Onboard: Select options
    Onboard->>Service: Install systemd/launchd service
    Service-->>Onboard: Service installed
    Onboard-->>You: Setup complete!
```

**You'll be prompted for:**

1. **Local or Remote gateway?**
   - Local: Gateway runs on this machine (recommended for beginners)
   - Remote: Gateway runs elsewhere, this is just a client

2. **Model provider:**
   - Anthropic (API key or Claude Pro OAuth)
   - OpenAI (API key or ChatGPT OAuth)
   - Google AI (API key)

3. **API key or OAuth:**
   - Paste your API key, or
   - Follow OAuth flow (opens browser)

4. **Channels to set up:**
   - WhatsApp (QR login shown later)
   - Telegram (need bot token)
   - Discord (need bot token)
   - Skip for now (add later)

5. **Install as background service?**
   - Yes (recommended) → systemd (Linux) or launchd (macOS)
   - No → you'll run `openclaw gateway` manually

6. **Generate gateway token?**
   - Yes (recommended, even for localhost)

### Step 2: Follow the Prompts

**Example interaction:**

```
🦞 OpenClaw Installer

✓ Node.js 22.1.0 detected
✓ npm 10.2.4 detected

Installing OpenClaw globally...
[...]
✓ OpenClaw 1.5.0 installed

Starting onboarding wizard...

? Gateway mode: Local (run gateway on this machine)
? Model provider: Anthropic
? How to authenticate: API Key
? Paste your Anthropic API key: sk-ant-api03-••••••••
? Set up channels now: Yes
? Which channels: WhatsApp, Telegram
? Telegram bot token: 123456:ABC-DEF...
? Install as background service: Yes
? Generate gateway token: Yes

✓ Config written to ~/.openclaw/openclaw.json
✓ Workspace created at ~/.openclaw/workspace
✓ Service installed (systemd user service)
✓ Gateway token generated and saved

Next steps:
1. Link WhatsApp: openclaw channels login
2. Start using: Send a message to your bot!
3. View dashboard: openclaw dashboard

Setup complete! 🎉
```

### Step 3: Verify Installation

```bash
# Check that openclaw is in your PATH
which openclaw
# Should show: /usr/local/bin/openclaw (or similar)

# Check version
openclaw --version
# Should show: 1.5.0 (or current version)

# Check if the Gateway service is running
openclaw gateway status
# Should show: ● openclaw.service - active (running)

# Quick health check
openclaw health
```

**Expected output:**
```
OpenClaw Health Check

Gateway:        ✓ Running (PID 12345)
Config:         ✓ Valid
Auth:           ✓ Anthropic API key configured
Workspace:      ✓ /Users/you/.openclaw/workspace
Channels:       ⚠ WhatsApp not paired
                ✓ Telegram connected
Model:          ✓ anthropic/claude-sonnet-4-5
Tools:          ✓ 12 tools available

Recommendations:
- Link WhatsApp: openclaw channels login
```

### Step 4: Link Your First Channel

**WhatsApp:**
```bash
openclaw channels login
```

This shows a QR code in your terminal. Scan it with WhatsApp (Settings → Linked Devices).

**Telegram:**
Already connected if you provided a bot token during setup.

**Discord:**
Already connected if you provided a bot token during setup.

---

## Method 2: Global npm Install (Manual)

If you prefer more control or the installer doesn't work:

### Step 1: Install OpenClaw

```bash
npm install -g openclaw@latest
```

**If you see `sharp` build errors:**
```bash
SHARP_IGNORE_GLOBAL_LIBVIPS=1 npm install -g openclaw@latest
```

### Step 2: Run Onboarding

```bash
openclaw onboard --install-daemon
```

Follow the same prompts as the installer method.

### Step 3: Verify

Same as installer method:
```bash
openclaw --version
openclaw gateway status
openclaw health
```

---

## Method 3: Docker (Containerized)

**Use case:** You want OpenClaw isolated in a container, or you're deploying to a server.

### Prerequisites

- Docker installed
- Basic Docker knowledge

### Quick Start

```bash
# Pull the official image
docker pull openclaw/openclaw:latest

# Run the container
docker run -d \
  --name openclaw \
  -p 18789:18789 \
  -v ~/.openclaw:/root/.openclaw \
  openclaw/openclaw:latest
```

### With Docker Compose

```yaml
# docker-compose.yml
version: '3.8'
services:
  openclaw:
    image: openclaw/openclaw:latest
    ports:
      - "18789:18789"
    volumes:
      - ~/.openclaw:/root/.openclaw
    environment:
      - ANTHROPIC_API_KEY=sk-ant-api03-...
      - TELEGRAM_BOT_TOKEN=123456:ABC-DEF...
    restart: unless-stopped
```

```bash
docker-compose up -d
```

> **Note:** Docker setup is covered in detail in the OpenClaw docs. For most users, the npm install is simpler.

---

## Method 4: From Source (For Developers)

**Use case:** You're contributing to OpenClaw, testing unreleased features, or want the latest bleeding-edge code.

### Step 1: Clone the Repo

```bash
git clone https://github.com/openclaw/openclaw.git
cd openclaw
```

### Step 2: Install Dependencies

```bash
pnpm install
```

> **Requirement:** You must use `pnpm` (not npm) for source installs.

### Step 3: Build the UI

```bash
pnpm ui:build
```

This auto-installs UI dependencies and bundles the dashboard.

### Step 4: Build OpenClaw

```bash
pnpm build
```

### Step 5: Run Onboarding

```bash
pnpm openclaw onboard --install-daemon
```

Or if you already have a global install:

```bash
openclaw onboard --install-daemon
```

### Step 6: Run the Gateway (Development Mode)

```bash
pnpm gateway:watch
```

This runs the gateway with hot-reload on TypeScript changes.

**For production from source:**
```bash
node openclaw.mjs gateway --port 18789
```

---

## Common Installation Issues

### Issue 1: `openclaw: command not found`

**Cause:** npm global bin directory not in `$PATH`

**Fix:**
```bash
# Check where npm installs globals
npm prefix -g

# Add to PATH (bash)
echo 'export PATH="$(npm prefix -g)/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc

# Add to PATH (zsh)
echo 'export PATH="$(npm prefix -g)/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

### Issue 2: `sharp` Installation Fails

**Cause:** System libvips conflicts with sharp's prebuilt binaries

**Fix:**
```bash
SHARP_IGNORE_GLOBAL_LIBVIPS=1 npm install -g openclaw@latest
```

Or install build tools:
```bash
# macOS
xcode-select --install

# Ubuntu/Debian
sudo apt install build-essential python3

# Then retry
npm install -g openclaw@latest
```

### Issue 3: Permission Denied (Linux/macOS)

**Cause:** Trying to write to system directories without sudo

**Fix:** Use `sudo` for global install:
```bash
sudo npm install -g openclaw@latest
```

Or configure npm to install to your home directory:
```bash
mkdir -p ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
source ~/.bashrc

# Then install without sudo
npm install -g openclaw@latest
```

### Issue 4: Gateway Won't Start (Port Already in Use)

**Cause:** Something else is using port 18789

**Fix:** Find what's using it:
```bash
lsof -i :18789
# Kill the process or change OpenClaw port
```

Or change OpenClaw's port:
```bash
openclaw gateway --port 19000
```

### Issue 5: `EACCES` on systemd Service Install (Linux)

**Cause:** Onboarding needs sudo to enable lingering

**Fix:**
```bash
# Enable lingering manually
sudo loginctl enable-linger $USER

# Then re-run onboarding
openclaw onboard --install-daemon
```

### Issue 6: Onboarding Hangs or Fails

**Cause:** Network issues, firewall, or missing dependencies

**Debug:**
```bash
# Check internet connectivity
curl -I https://api.anthropic.com

# Run onboarding with verbose logging
DEBUG=openclaw:* openclaw onboard --install-daemon

# Skip onboarding and configure manually
openclaw config set agents.defaults.model anthropic/claude-sonnet-4-5
```

---

## Switching Install Methods

You can switch between install methods later.

### npm → Source

```bash
# Clone the repo
git clone https://github.com/openclaw/openclaw.git
cd openclaw
pnpm install
pnpm build

# Update the service to use source
openclaw doctor
# Follow prompts to update service entrypoint
```

### Source → npm

```bash
# Install globally
npm install -g openclaw@latest

# Update the service
openclaw doctor
```

`openclaw doctor` detects both install types and can update the service to point at the right entrypoint.

---

## Post-Installation Verification Checklist

After installation, verify everything is ready:

- [ ] `openclaw --version` shows the version number
- [ ] `openclaw gateway status` shows "active (running)"
- [ ] `openclaw health` reports no critical errors
- [ ] Config exists: `cat ~/.openclaw/openclaw.json`
- [ ] Workspace exists: `ls ~/.openclaw/workspace/`
- [ ] At least one auth method configured (API key or OAuth)
- [ ] (Optional) Channel paired (WhatsApp QR or Telegram token)

**If all checks pass, installation is complete!**

---

## 🔬 Hands-On Exercise

Let's verify your installation is working:

```bash
# 1. Check installation
openclaw --version

# 2. Check the Gateway
openclaw gateway status

# 3. View the config
openclaw config get | head -20

# 4. Test the CLI → Gateway connection
openclaw health

# 5. Open the dashboard
openclaw dashboard
```

**Expected:**
1. Version number displays (e.g., `1.5.0`)
2. Gateway shows "active (running)"
3. Config displays in JSON format
4. Health check passes (or shows what needs fixing)
5. Browser opens to `http://127.0.0.1:18789/`

**If any step fails:**
- Re-read the Common Issues section
- Check logs: `openclaw logs --follow`
- Run: `openclaw doctor` for automated diagnostics

---

## What's Next?

Now that OpenClaw is installed:
- **Module 3:** Configure your agent (model, auth, workspace)
- **Module 4:** Connect channels (WhatsApp, Telegram, Discord)
- **Module 5:** Customize your agent's personality and behavior

**You can also:**
- Explore the dashboard (`openclaw dashboard`)
- Send a test message if you already paired a channel
- Read the config: `cat ~/.openclaw/openclaw.json`

---

## Key Takeaways

- [ ] The **installer script** is the easiest method for most users
- [ ] Onboarding wizard handles config, service install, and workspace setup
- [ ] `openclaw gateway status` shows if the Gateway is running
- [ ] `openclaw health` is your go-to diagnostic command
- [ ] `openclaw doctor` fixes common issues automatically
- [ ] Switching between install methods is possible with `openclaw doctor`
- [ ] The Gateway runs as a systemd (Linux) or launchd (macOS) service by default

---

**Next:** Let's configure your agent and set up authentication!

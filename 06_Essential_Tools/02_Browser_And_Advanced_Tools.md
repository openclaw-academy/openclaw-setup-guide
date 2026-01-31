# Browser, Nodes, and Advanced Tools

Beyond files and shell, OpenClaw can control browsers, interact with mobile devices, manage automation, and coordinate multiple agent sessions.

## Browser Tool

The `browser` tool controls a dedicated Chrome/Chromium instance for web automation.

### Basic Actions

```
browser action="status"     → Check if browser is running
browser action="start"      → Start the browser
browser action="open" targetUrl="https://github.com" → Open URL
browser action="snapshot"   → Get page content (accessibility tree)
browser action="screenshot" → Capture the page as an image
browser action="act" request={kind:"click", ref:"e12"} → Click element
```

### Automation Workflow

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    A["Open URL"] --> B["Snapshot<br/>(get refs)"]
    B --> C["Act<br/>(click/type)"]
    C --> D["Snapshot<br/>(verify)"]
    D --> E["Screenshot<br/>(if needed)"]
```

Example: Log into a website
```
1. browser action="open" targetUrl="https://example.com/login"
2. browser action="snapshot" → Returns refs like e12, e13, e14
3. browser action="act" request={kind:"type", ref:"e12", text:"user@email.com"}
4. browser action="act" request={kind:"type", ref:"e13", text:"password123"}
5. browser action="act" request={kind:"click", ref:"e14"} // Login button
6. browser action="snapshot" → Verify logged in
```

### Configuration

```json
{
  browser: {
    enabled: true,
    defaultProfile: "openclaw",
    profiles: {
      openclaw: { cdpPort: 18800, color: "#FF4500" }
    }
  }
}
```

> **Tip:** Use `browser action="screenshot"` when you need visual confirmation of what the page looks like. The agent can analyze the screenshot to verify UI state.

## Nodes Tool

Nodes are paired devices (iOS, Android, macOS) that extend your agent's reach.

### Node Capabilities

- **Camera** — Snap photos, record clips
- **Screen** — Record screen content
- **Location** — Get device GPS position
- **Notifications** — Send native notifications
- **Commands** — Run shell commands on the node

### Common Actions

```
nodes action="status"                    → List connected nodes
nodes action="describe" node="iphone"    → Get node capabilities
nodes action="camera_snap" node="iphone" facing="back" → Take a photo
nodes action="notify" node="mac" title="Alert" body="Check this" 
nodes action="location_get" node="iphone" → Get GPS position
```

### Node Pairing

Nodes must be paired before use:

1. Install the OpenClaw app on the device
2. Connect to the Gateway (same network or via Tailscale)
3. Approve the pairing request: `openclaw pairing approve node <code>`

> **Key:** Camera and screen capture require explicit user consent on the device. The agent can't silently capture without notification.

## Session Tools

Manage multiple conversations and sub-agents.

### `sessions_list`
List active sessions:
```
sessions_list activeMinutes=30 messageLimit=3
→ Returns recent sessions with last 3 messages each
```

### `sessions_send`
Send a message to another session:
```
sessions_send sessionKey="agent:main:telegram:dm:123" message="Hello there"
```

### `sessions_spawn`
Start a background sub-agent task:
```
sessions_spawn task="Research competitors" agentId="scout" label="competitor-research-1"
→ Runs in background, announces when complete
```

> **Tip:** Sub-agents are great for long-running tasks. Spawn the task, continue your conversation, and get notified when it's done.

## Automation Tools

### `cron`
Manage scheduled jobs:
```
cron action="list"         → Show all cron jobs
cron action="add" job={...} → Create a new job
cron action="remove" jobId="abc" → Delete a job
cron action="run" jobId="abc" → Trigger immediately
```

Job types:
- `systemEvent` — Inject text into a session (main sessions)
- `agentTurn` — Run a full agent turn (isolated sessions)

### `gateway`
Control the Gateway process:
```
gateway action="restart"      → Restart the Gateway
gateway action="config.get"   → Get current config
gateway action="config.patch" → Apply partial config update
gateway action="update.run"   → Update OpenClaw
```

> **Warning:** Gateway restart and update commands are disabled by default. Enable with `commands.restart: true` in config.

## Message Tool

Send messages across channels:
```
message action="send" channel="whatsapp" target="+15551234567" message="Hello"
message action="react" channel="telegram" messageId="123" emoji="👍"
message action="poll" channel="discord" pollQuestion="Best option?" pollOption=["A","B","C"]
```

> **Key:** Message sends from within an active session are constrained to that session's target to prevent cross-context leaks.

## Tool Security Summary

| Tool | Risk Level | Recommendation |
|:-----|:-----------|:---------------|
| `read` | Medium | Consider sandboxing sensitive directories |
| `write`/`edit` | High | Use sandboxing; restrict to workspace |
| `exec`/`process` | 🔴 Critical | Require elevated allowlist; consider disabling |
| `browser` | High | Sandboxed browser option available |
| `nodes` | Medium | Requires explicit pairing approval |
| `cron` | Medium | Review job payloads |
| `gateway` | 🔴 Critical | Keep restart/update disabled unless needed |

---

*Next: Knowledge Check →*

# Leveling Up — What Comes Next

Congratulations! You've built your first OpenClaw agent. But this is just the beginning. Let's look at where to go from here.

## Immediate Next Steps

### 1. Take Course 2: Security Hardening

> **Critical:** Your agent runs with your permissions. A misconfigured agent can leak files, expose credentials, or take actions you didn't intend.

Course 2 covers:
- Prompt injection attacks and defenses
- Sandboxing and Docker isolation
- Secrets management and credential rotation
- Audit logging and incident response
- Real-world security scenarios

👉 **[OpenClaw Security Hardening →](https://openclaw.academy/courses/security-hardening)**

### 2. Join the Community

You're not alone. The OpenClaw community is active and helpful:

- **Discord:** [discord.gg/clawd](https://discord.gg/clawd) — Real-time help, showcase your builds
- **GitHub:** [github.com/openclaw/openclaw](https://github.com/openclaw/openclaw) — Report issues, contribute
- **ClawdHub:** [clawdhub.com](https://clawdhub.com) — Skills marketplace

> **Tip:** When asking for help, always include `openclaw status --all` output. It gives helpers the full picture of your setup.

### 3. Explore Advanced Features

Features you didn't cover in this course:

| Feature | What It Does | When to Use |
|:--------|:-------------|:------------|
| **Multi-agent** | Multiple agents with different personas | Work/personal separation, specialized agents |
| **Sandboxing** | Docker isolation for non-main sessions | When sharing access with family/team |
| **Sub-agents** | Spawn background tasks | Long-running research, parallel work |
| **Nodes** | Control mobile devices | Camera capture, location, device commands |
| **Heartbeats** | Proactive periodic check-ins | Morning briefings, monitoring tasks |
| **Skills authoring** | Create custom skills | When you have repeating workflows |

## Advanced Configurations

### Multi-Agent Setup

Run different agents for different contexts:

```json5
{
  agents: {
    list: [
      { id: "personal", workspace: "~/.openclaw/workspace-personal", default: true },
      { id: "work", workspace: "~/.openclaw/workspace-work" },
      { id: "family", workspace: "~/.openclaw/workspace-family" }
    ]
  },
  bindings: [
    { agentId: "personal", match: { channel: "whatsapp", accountId: "personal" } },
    { agentId: "work", match: { channel: "slack" } },
    { agentId: "family", match: { channel: "telegram" } }
  ]
}
```

### Sandboxing for Shared Access

When others use your agent:

```json5
{
  agents: {
    defaults: {
      sandbox: {
        mode: "non-main",     // Sandbox everyone except your main session
        scope: "agent",       // One sandbox per agent
        workspaceAccess: "ro" // Read-only access to workspace
      }
    }
  }
}
```

### Heartbeat for Proactive Behavior

Get morning briefings automatically:

```json5
{
  agents: {
    defaults: {
      heartbeat: {
        every: "30m",
        target: "whatsapp",
        to: "+15555550123"
      }
    }
  }
}
```

Create a `HEARTBEAT.md`:
```markdown
# HEARTBEAT.md

On each heartbeat:
1. Check calendar for upcoming events (next 2 hours)
2. Check for pending reminders
3. If nothing notable, reply HEARTBEAT_OK
4. If something needs attention, alert the user
```

## Building More Agents

Now that you understand the basics, here are agent ideas to try:

### Code Assistant
```
Tools: exec, process, read, write, edit, browser
Purpose: Help with development tasks, debugging, git operations
```

### Research Agent
```
Tools: web_search, web_fetch, browser, memory
Purpose: Gather information, summarize sources, maintain research notes
```

### Home Automation
```
Tools: nodes, cron, exec (allowlisted commands only)
Purpose: Control smart home devices, monitor sensors, scheduled tasks
```

### Team Support Bot
```
Tools: web_search, memory, sessions
Purpose: Answer team questions in Slack/Discord, maintain team wiki
```

## Resources

### Documentation
- **OpenClaw Docs:** [docs.openclaw.ai](https://docs.openclaw.ai)
- **Configuration Reference:** `/gateway/configuration`
- **Security Guide:** `/gateway/security`

### Learning
- **Course 2:** Security Hardening
- **Course 3:** Advanced Workflows (coming soon)
- **ClawdHub Skills:** Ready-to-use capabilities

### Community
- **Discord:** Real-time help
- **GitHub Discussions:** Feature requests, ideas
- **X/Twitter:** @openclaw_ai

## Keep Iterating

Your agent will evolve over time. Keep these habits:

1. **Backup your workspace** — Git commit regularly
2. **Review memory** — Curate MEMORY.md monthly
3. **Audit security** — Run `openclaw security audit --deep` weekly
4. **Stay updated** — `npm install -g openclaw@latest` for new features

## Thank You

You've completed Course 1: Setting Up OpenClaw Safely. You now understand:

- ✅ What OpenClaw is and how it works
- ✅ How to install on any platform
- ✅ How to configure models and authentication
- ✅ How to connect chat channels
- ✅ How to shape your agent's personality
- ✅ What tools are available
- ✅ How to build and iterate on an agent

**What you build next is up to you.** 🚀

---

*Next: Final Assessment →*

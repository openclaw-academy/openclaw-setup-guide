# Planning Your Agent

You've learned the architecture, installed OpenClaw, configured models and channels, understood the workspace, and explored the tools. Now it's time to build something useful.

## Before You Start

Great agents start with clear answers to three questions:

1. **What problem does it solve?**
2. **Who is it for?** (Just you? Family? Team?)
3. **What should it NOT do?**

Let's work through an example: a personal assistant agent.

## Example: Personal Assistant Agent

### Problem Statement

> "I want an AI assistant that helps me stay organized — managing calendar, reminders, and quick research — available through WhatsApp."

### Design Decisions

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TD
    A["Who uses it?"] --> B["Just me (single user)"]
    
    C["What channels?"] --> D["WhatsApp (primary)"]
    D --> D2["Control UI (backup)"]
    
    E["What can it do?"] --> F["Read calendar"]
    E --> G["Set reminders"]
    E --> H["Web search"]
    E --> I["Read/write notes"]
    
    J["What can't it do?"] --> K["❌ Send emails"]
    J --> L["❌ Access banking"]
    J --> M["❌ Post to social media"]
    
    style B fill:#22c55e,color:#fff
    style K fill:#ef4444,color:#fff
    style L fill:#ef4444,color:#fff
    style M fill:#ef4444,color:#fff
```

### Planned Configuration

Based on our design:

```json
{
  // Gateway with token auth
  gateway: {
    auth: { token: "${OPENCLAW_GATEWAY_TOKEN}" }
  },
  
  // Single agent, Sonnet for daily use
  agents: {
    defaults: {
      workspace: "~/.openclaw/workspace",
      model: { primary: "anthropic/claude-sonnet-4-5" }
    }
  },
  
  // WhatsApp: only my number
  channels: {
    whatsapp: {
      dmPolicy: "allowlist",
      allowFrom: ["+15555550123"],
      groups: { "*": { requireMention: true } }
    }
  },
  
  // Tools: allow web, files, cron; deny exec
  tools: {
    allow: ["group:fs", "group:web", "group:memory", "cron"],
    deny: ["exec", "process", "browser"]
  }
}
```

### Planned Workspace Files

**SOUL.md:**
```markdown
# SOUL.md

## Who I Am
A helpful personal assistant. Direct, efficient, no fluff.

## Communication Style
- Short responses unless detail is needed
- Use bullet points for lists
- Proactively remind about upcoming events

## Boundaries
- Never send messages to other people without explicit permission
- Ask before making calendar changes
- Don't access sensitive files (banking, medical)
```

**AGENTS.md:**
```markdown
# AGENTS.md

## Daily Routine
- Check calendar on first morning message
- Review reminders
- Note anything urgent

## Tools I Use
- Google Calendar: gog calendar
- Reminders: cron tool
- Notes: memory/YYYY-MM-DD.md

## Rules
- Always confirm before creating calendar events
- Save important information immediately
```

**USER.md:**
```markdown
# USER.md

- Name: Alex
- Timezone: America/New_York
- Work: Remote software developer
- Preferences: Morning person, prefers text over voice
```

## Planning Checklist

Before building, check off:

- [ ] **Purpose defined** — Clear problem statement
- [ ] **User scope** — Who can access (just you, team, public?)
- [ ] **Channel decided** — WhatsApp, Telegram, or other?
- [ ] **Model selected** — Which AI? (Consider cost vs capability)
- [ ] **Tool restrictions** — What should be allowed/denied?
- [ ] **Personality drafted** — SOUL.md outline
- [ ] **Security reviewed** — DM policy, allowlists, elevated access

## Iteration Mindset

Your first version won't be perfect. Plan to iterate:

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    A["Build v1"] --> B["Use for a week"]
    B --> C["Note friction points"]
    C --> D["Update workspace files"]
    D --> E["Adjust config"]
    E --> B
```

> **Tip:** Start simple. Add capabilities as you discover needs. It's easier to add than to lock down later.

## Common First-Agent Patterns

| Pattern | Use Case | Key Tools |
|:--------|:---------|:----------|
| **Personal assistant** | Calendar, reminders, notes | cron, memory, group:web |
| **Code helper** | Dev tasks, git, debugging | exec, group:fs, browser |
| **Research agent** | Gather info, summarize | group:web, browser |
| **Home automation** | Control devices, monitoring | nodes, cron |
| **Team bot** | Answer questions in Slack/Discord | group:web, sessions |

## Security Before You Build

Before implementing, review your security posture:

1. **Who can message?** — Use allowlist or pairing, never open
2. **What tools are enabled?** — Deny risky tools (exec) unless needed
3. **Elevated access?** — Only allow for your own number
4. **Group behavior?** — Require mentions, restrict by group ID
5. **Gateway auth?** — Token configured and stored securely

> **Key:** Course 2 (Security Hardening) goes deep on all of this. For now, the safe defaults from onboarding are a good start.

---

*Next: Building and Testing →*

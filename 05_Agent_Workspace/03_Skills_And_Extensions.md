# Skills and Extensions

Skills extend your agent's capabilities. They're markdown files with instructions that teach the agent how to use specific tools, APIs, or workflows.

## How Skills Work

Skills are loaded from three locations (workspace wins on name conflict):

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    A["🎁 Bundled<br/>Shipped with install"] --> D["Skill Loader"]
    B["📦 Managed<br/>~/.openclaw/skills/"] --> D
    C["📁 Workspace<br/>&lt;workspace&gt;/skills/"] --> D
    
    D --> E["Agent Context"]
    
    style C fill:#22c55e,color:#fff
```

1. **Bundled** — Built into OpenClaw (basic tools, common integrations)
2. **Managed** — Installed from ClawdHub or manually (`~/.openclaw/skills/`)
3. **Workspace** — Your custom skills (`<workspace>/skills/`)

## Skill Structure

A skill is a directory with at least a `SKILL.md` file:

```
skills/
└── my-calendar/
    ├── SKILL.md          ← Required: instructions for the agent
    ├── scripts/          ← Optional: helper scripts
    │   └── sync.sh
    └── references/       ← Optional: reference docs
        └── api-spec.md
```

### SKILL.md Format

```markdown
---
name: my-calendar
description: Access Google Calendar for scheduling and reminders
---

# My Calendar Skill

Use `gog calendar` to interact with Google Calendar.

## Common Commands

- List today's events: `gog calendar events primary --today`
- Create an event: `gog calendar create primary --title "Meeting" --start "2pm" --end "3pm"`
- Search events: `gog calendar search "project kickoff" --week`

## When to Use

- User asks about their schedule
- User wants to create or modify calendar events
- User mentions meetings, appointments, or reminders
```

> **Key:** Skills don't add new tools — they teach the agent how to use existing tools (like `exec` or `browser`) for specific tasks. The skill content is injected into the agent's context when relevant.

## Installing Skills from ClawdHub

ClawdHub is the skill marketplace. Install skills via CLI:

```bash
# Search for skills
clawdhub search "gmail"

# Install a skill
clawdhub install gmail-skill

# Update all installed skills
clawdhub update --all

# List installed skills
clawdhub list
```

Installed skills go to `~/.openclaw/skills/`.

## Creating Your Own Skills

1. Create the skill directory:

```bash
mkdir -p ~/.openclaw/workspace/skills/my-skill
```

2. Write the SKILL.md:

```markdown
---
name: my-skill
description: Custom skill for my specific workflow
---

# My Custom Skill

Instructions for the agent...
```

3. The skill is automatically loaded on next session.

## Skill Configuration

Control which skills are loaded:

```json
{
  skills: {
    // Only allow these bundled skills
    allowBundled: ["web-search", "browser"],
    
    // Extra skill directories
    load: {
      extraDirs: ["~/my-skills", "/shared/team-skills"]
    },
    
    // Per-skill overrides
    entries: {
      "gmail-skill": {
        enabled: true,
        apiKey: "your-gmail-api-key"
      },
      "experimental-skill": {
        enabled: false  // Disable this skill
      }
    }
  }
}
```

## Plugins vs Skills

| Feature | Skills | Plugins |
|:--------|:-------|:--------|
| **What they are** | Markdown instructions | JavaScript/TypeScript code |
| **What they do** | Teach agent workflows | Add new tools or channels |
| **Installation** | ClawdHub or manual | npm/extensions directory |
| **Examples** | Gmail workflow, Calendar usage | Mattermost channel, Voice calls |

## Installing Plugins

Plugins add actual functionality (new tools, channels, etc.):

```bash
# List available plugins
openclaw plugins list

# Install a plugin
openclaw plugins install @openclaw/mattermost

# Installed plugins go to ~/.openclaw/extensions/
```

Configure plugins in your config:

```json
{
  plugins: {
    enabled: true,
    entries: {
      "voice-call": {
        enabled: true,
        config: {
          provider: "twilio"
        }
      }
    }
  }
}
```

## Best Practices

1. **Keep skills focused** — One skill per workflow/integration
2. **Include examples** — Show the agent exactly how commands should look
3. **Document when to use** — Help the agent know when to apply the skill
4. **Test before sharing** — Verify the skill works in your environment
5. **Version control** — Keep workspace skills in your git repo

---

*Next: Knowledge Check →*

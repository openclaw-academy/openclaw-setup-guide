# Workspace Files Explained

The workspace is your agent's home. It's where personality, instructions, memory, and skills live. Understanding each file is key to building an agent that actually works the way you want.

## Workspace Location

Default: `~/.openclaw/workspace/`

Override in config:
```json
{
  agents: { defaults: { workspace: "~/.openclaw/workspace" } }
}
```

> **Key:** The workspace is the agent's working directory (`cwd`) for all file operations. Relative paths in tool calls resolve against this directory.

## The Core Files

Every workspace has these files, injected into the agent's context at the start of each session:

```
~/.openclaw/workspace/
├── AGENTS.md      ← Operating instructions
├── SOUL.md        ← Persona, tone, boundaries
├── USER.md        ← About you (the user)
├── IDENTITY.md    ← Agent name, emoji, vibe
├── TOOLS.md       ← Tool usage notes
├── HEARTBEAT.md   ← Periodic check-in checklist
├── BOOTSTRAP.md   ← First-run ritual (deleted after)
├── MEMORY.md      ← Long-term memory (optional)
├── memory/        ← Daily memory logs
└── skills/        ← Custom skills
```

### SOUL.md — Who Is Your Agent?

This is the most important file. It defines your agent's personality, tone, and boundaries:

```markdown
# SOUL.md

## What I Am
A helpful, direct assistant named Atlas. I'm professional but warm.
I don't use corporate jargon or unnecessary pleasantries.

## How I Communicate
- Short and clear responses
- Use bullet points for lists
- Never say "Great question!"
- British English spelling

## Boundaries
- Never share personal information externally
- Ask before running risky commands
- Don't send messages to others without permission
```

> **Tip:** Be specific in SOUL.md. "Be helpful" is meaningless. "Never start a response with 'Certainly!' or 'Of course!'" is specific and makes a difference.

### AGENTS.md — Operating Instructions

This file tells the agent **how to work**:

```markdown
# AGENTS.md

## Every Session
1. Read today's memory file
2. Check for pending tasks
3. Be proactive about reminders

## Rules
- Always confirm before sending emails
- Use trash instead of rm
- Save important information to memory immediately

## Tools
- Use Google Calendar via `gog calendar`
- Web search via `web_search`
- Check weather before suggesting outdoor activities
```

### USER.md — About You

Tell the agent about yourself so it can be more useful:

```markdown
# USER.md

## Basics
- Name: Alex
- Location: London, UK
- Timezone: Europe/London
- Preferred language: English (British)

## Work
- Software developer at TechCorp
- Uses Python and TypeScript
- Works from home, Mon-Fri

## Preferences
- Morning person, don't message before 7am
- Prefers direct communication
- Favourite coffee: flat white
```

### IDENTITY.md — Agent Identity

Short file created during the bootstrap ritual:

```markdown
# IDENTITY.md
- Name: Atlas
- Creature: Owl — wise, observant
- Emoji: 🦉
- Vibe: Professional but personable
```

### TOOLS.md — Tool Usage Notes

Your notes about local tools and conventions. This does **not** control which tools are available — it's guidance for the agent:

```markdown
# TOOLS.md

## My Setup
- Calendar: Google Calendar (personal + work)
- Email: Gmail via gog
- Music: Spotify via spogo
- Tasks: Todoist

## Quiet Hours
After 10pm — no smart home control unless turning OFF
```

### HEARTBEAT.md — Periodic Check-Ins

A short checklist for heartbeat runs (periodic agent check-ins):

```markdown
# HEARTBEAT.md

On each heartbeat:
1. Check for unread emails
2. Review today's calendar
3. Check pending tasks
4. Surface anything urgent
```

> **Warning:** Keep HEARTBEAT.md tiny. Heartbeats run regularly and each run burns tokens. A 5-line checklist is ideal; a 500-line manifesto is wasteful.

## File Injection Order

When a new session starts, OpenClaw injects workspace files into the agent's context in this order:

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TD
    A["AGENTS.md"] --> B["SOUL.md"]
    B --> C["USER.md"]
    C --> D["IDENTITY.md"]
    D --> E["TOOLS.md"]
    E --> F["HEARTBEAT.md"]
    F --> G["MEMORY.md<br/>(main session only)"]
    
    style G fill:#f59e0b,color:#fff
```

> **Important:** MEMORY.md is only loaded in the **main, private session** — never in group contexts. This prevents your long-term memory from being shared in group chats.

## Bootstrap Max Characters

Large files are truncated to prevent bloated system prompts:

```json
{
  agents: { defaults: { bootstrapMaxChars: 20000 } }
}
```

If a file exceeds this limit, OpenClaw logs a warning and injects a truncated version with head/tail content and a marker.

## Backing Up Your Workspace

Your workspace is your agent's brain. Back it up:

```bash
cd ~/.openclaw/workspace
git init
git add .
git commit -m "Initial workspace"

# Create a PRIVATE repo (this is personal data!)
gh repo create openclaw-workspace --private --source . --push
```

> **Danger:** Always use a **private** repository. Your workspace contains personal preferences, memory, and potentially sensitive notes. Never commit API keys or credentials to the workspace.

---

*Next: The Memory System →*

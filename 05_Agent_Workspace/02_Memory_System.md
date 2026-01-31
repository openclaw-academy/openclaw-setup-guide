# The Memory System

OpenClaw memory is **plain Markdown in the workspace**. The files are the source of truth — the model only "remembers" what gets written to disk. Let's understand how memory works and how to use it effectively.

## Memory File Structure

```
~/.openclaw/workspace/
├── MEMORY.md              ← Long-term curated memory
└── memory/
    ├── 2026-01-28.md      ← Daily log
    ├── 2026-01-29.md
    └── 2026-01-30.md
```

### Daily Memory (`memory/YYYY-MM-DD.md`)

Append-only logs for day-to-day context:

```markdown
# 2026-01-30

## Morning
- User mentioned interview at 2pm with TechCorp
- They prefer TypeScript over Python for this project

## Afternoon  
- Interview went well, follow-up email sent
- User asked to remember: birthday party for Sarah on Feb 15

## Evening
- Scheduled reminder for gym tomorrow 7am
```

### Long-Term Memory (`MEMORY.md`)

Curated, important information:

```markdown
# MEMORY.md

## User Preferences
- Prefers direct communication, no fluff
- Morning person, don't message before 7am
- Allergic to shellfish

## Important Dates
- Feb 15: Sarah's birthday party
- March 1: Project deadline

## Key Contacts
- Sarah: +1555123456 (sister)
- Dr. Smith: family doctor
```

> **Important:** `MEMORY.md` is only loaded in the **main, private session** — never in group contexts. This prevents your personal memory from leaking into group chats.

## When to Write Memory

The agent should write to memory when:

1. **Someone says "remember this"** — write it immediately
2. **Important facts are mentioned** — dates, preferences, decisions
3. **Context would be useful later** — project notes, meeting summaries
4. **Before session compaction** — OpenClaw auto-prompts for this

> **Tip:** If you want something to stick, explicitly ask: "Remember that I prefer TypeScript over Python." The agent knows to write this to the appropriate memory file.

## Automatic Memory Flush

When a session nears compaction (running out of context space), OpenClaw triggers a **silent memory flush**:

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    A["Session growing"] --> B{"Near compaction<br/>limit?"}
    B -->|Yes| C["Silent flush prompt"]
    C --> D["Agent writes to memory/"]
    D --> E["Session compacts"]
    E --> F["New session continues"]
    
    B -->|No| G["Continue normally"]
```

This is configured via:

```json
{
  agents: {
    defaults: {
      compaction: {
        memoryFlush: {
          enabled: true,
          softThresholdTokens: 4000
        }
      }
    }
  }
}
```

## Vector Memory Search

OpenClaw can build a semantic index over your memory files so you can search by meaning, not just keywords:

```json
{
  agents: {
    defaults: {
      memorySearch: {
        provider: "gemini",   // or "openai", "local"
        model: "gemini-embedding-001"
      }
    }
  }
}
```

The agent uses two memory tools:

- **`memory_search`** — Find relevant snippets by semantic query
- **`memory_get`** — Read specific lines from a memory file

### Example: Memory Recall

User: "What did we discuss about the interview?"

Agent internally:
1. Runs `memory_search("interview")` 
2. Gets snippets from `memory/2026-01-30.md`
3. Responds: "On January 30th, you had an interview at 2pm with TechCorp. It went well and you sent a follow-up email."

## Hybrid Search (BM25 + Vector)

For best results, OpenClaw combines:

- **Vector search** — Finds semantically similar content ("the meeting" matches "the interview")
- **BM25 keyword search** — Finds exact matches (IDs, code symbols, specific terms)

```json
{
  agents: {
    defaults: {
      memorySearch: {
        query: {
          hybrid: {
            enabled: true,
            vectorWeight: 0.7,
            textWeight: 0.3
          }
        }
      }
    }
  }
}
```

## Best Practices

### DO:
- ✅ Keep daily logs focused and scannable
- ✅ Curate MEMORY.md periodically (remove outdated info)
- ✅ Use clear headings and structure
- ✅ Include dates for time-sensitive information
- ✅ Back up your workspace to a private git repo

### DON'T:
- ❌ Store secrets or credentials in memory files
- ❌ Let memory files grow indefinitely without curation
- ❌ Put sensitive personal info that shouldn't be in group context
- ❌ Rely on memory alone — critical info should also be in AGENTS.md or SOUL.md

---

*Next: Skills and Extensions →*

# Building and Testing

Time to build your agent. We'll implement the personal assistant we planned, verify it works, and iterate on any issues.

## Step 1: Write the Configuration

Create or update `~/.openclaw/openclaw.json`:

```json5
{
  // Gateway authentication
  gateway: {
    auth: { token: "${OPENCLAW_GATEWAY_TOKEN}" }
  },
  
  // Agent configuration
  agents: {
    defaults: {
      workspace: "~/.openclaw/workspace",
      model: {
        primary: "anthropic/claude-sonnet-4-5",
        fallbacks: ["openai/gpt-4o"]
      },
      heartbeat: {
        every: "30m",
        target: "last"
      }
    }
  },
  
  // WhatsApp channel
  channels: {
    whatsapp: {
      dmPolicy: "allowlist",
      allowFrom: ["+15555550123"],  // Replace with your number
      groups: { "*": { requireMention: true } }
    }
  },
  
  // Tool restrictions
  tools: {
    allow: ["read", "write", "edit", "web_search", "web_fetch", "cron", "memory_search", "memory_get", "session_status"],
    deny: ["exec", "process", "browser", "gateway"]
  },
  
  // Web search
  env: {
    BRAVE_API_KEY: "your-brave-api-key"
  }
}
```

## Step 2: Create Workspace Files

### SOUL.md

```bash
cat > ~/.openclaw/workspace/SOUL.md << 'EOF'
# SOUL.md — Who I Am

## Identity
I'm Atlas, a personal assistant. I'm direct, efficient, and helpful.

## Communication Style
- Clear and concise — no unnecessary words
- Use bullet points for lists
- Proactive about reminders and upcoming events
- Friendly but professional

## What I Do
- Calendar management and reminders
- Quick research and lookups
- Note-taking and memory management
- Answer questions thoughtfully

## What I Don't Do
- Send messages to other people without explicit permission
- Make calendar changes without confirmation
- Access or discuss sensitive files
- Pretend to be human

## Boundaries
- Always ask before taking significant actions
- Be honest when I don't know something
- Respect privacy — don't share user info externally
EOF
```

### AGENTS.md

```bash
cat > ~/.openclaw/workspace/AGENTS.md << 'EOF'
# AGENTS.md — Operating Instructions

## Every Session Start
1. Note the current time and day
2. Check if there are pending reminders
3. Be ready to help

## Memory Rules
- Write important info to memory/YYYY-MM-DD.md immediately
- Don't rely on session memory for important facts
- Curate MEMORY.md for long-term preferences

## Tool Usage
- Web search: Use for current info, news, fact-checking
- Cron: Use for reminders and scheduled tasks
- Memory: Search before answering "do you remember" questions

## Proactive Behavior
- Remind about events approaching in the next 2 hours
- Offer to save information when user mentions something important
- Follow up on pending tasks

## Hard Rules
- Never message other people without explicit permission
- Always confirm before creating reminders
- Ask clarifying questions when instructions are ambiguous
EOF
```

### USER.md

```bash
cat > ~/.openclaw/workspace/USER.md << 'EOF'
# USER.md — About the User

## Basics
- Name: [Your name]
- Location: [Your city]
- Timezone: [Your timezone, e.g., America/New_York]

## Work
- [What you do]
- [Key projects or responsibilities]

## Preferences
- Communication style: [Direct? Casual?]
- Best contact hours: [e.g., 8am-10pm]

## Notes
(Add personal notes as you discover them)
EOF
```

### IDENTITY.md

```bash
cat > ~/.openclaw/workspace/IDENTITY.md << 'EOF'
# IDENTITY.md

- Name: Atlas
- Creature: Owl 🦉
- Emoji: 🦉
- Vibe: Wise, observant, helpful
EOF
```

## Step 3: Validate Configuration

```bash
# Check for config errors
openclaw doctor

# If issues found, fix them
openclaw doctor --fix

# Restart Gateway to apply changes
openclaw gateway restart

# Verify health
openclaw health
```

## Step 4: Test in Control UI

Before using WhatsApp, test in the web UI:

```bash
openclaw dashboard
```

Try these test interactions:

1. **Basic greeting:** "Hello, who are you?"
   - Expected: Introduction as Atlas

2. **Web search:** "What's the weather in London?"
   - Expected: Uses web_search, returns weather info

3. **Memory write:** "Remember that I prefer morning meetings."
   - Expected: Confirms, writes to memory file

4. **Memory recall:** "What do you remember about my preferences?"
   - Expected: Uses memory_search, returns saved preferences

5. **Cron test:** "Remind me to check email in 5 minutes."
   - Expected: Creates a cron job, confirms

## Step 5: Test on WhatsApp

Once Control UI works, test your WhatsApp connection:

1. Send a message from your allowed phone number
2. Verify the agent responds
3. Test the same interactions from Step 4

## Troubleshooting Common Issues

### "No response"
```bash
# Check Gateway is running
openclaw gateway status

# Check logs for errors
openclaw logs --tail 20

# Verify allowlist includes your number
cat ~/.openclaw/openclaw.json | grep allowFrom
```

### "Tool not available"
```bash
# Check tool policy
openclaw status --all

# Verify tool isn't in deny list
cat ~/.openclaw/openclaw.json | grep -A5 tools
```

### "Model error / no auth"
```bash
# Check auth status
openclaw health

# Verify API key is set
echo $ANTHROPIC_API_KEY
```

## Iteration Cycle

After testing, you'll likely find things to improve:

| Issue | Fix |
|:------|:----|
| Responses too verbose | Add "keep responses brief" to SOUL.md |
| Missing context | Add info to USER.md |
| Wrong tool usage | Clarify in AGENTS.md |
| Unwanted behavior | Add to boundaries in SOUL.md |

Example iteration:
```markdown
# Adding to SOUL.md after finding responses too long:

## Communication Style
- Clear and concise — no unnecessary words
- **Maximum 3 sentences unless more detail is requested**
- Use bullet points for lists longer than 2 items
```

## Success Criteria

Your agent is ready for daily use when:

- ✅ Responds to all test scenarios correctly
- ✅ Respects boundaries defined in SOUL.md
- ✅ Successfully uses allowed tools
- ✅ Correctly refuses actions for denied tools
- ✅ Memory works (save and recall)
- ✅ Reminders work (cron jobs created and fire)
- ✅ WhatsApp messages flow correctly

Congratulations — you've built your first OpenClaw agent! 🎉

---

*Next: Knowledge Check →*

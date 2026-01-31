# Core Tools — Files, Shell, and Web

OpenClaw comes with powerful built-in tools. Understanding what's available helps you work with your agent effectively — and helps you decide what to restrict for security.

## Tool Categories

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TD
    subgraph Core["Core Tools"]
        FS["📁 File System<br/>read, write, edit"]
        SH["🖥️ Shell<br/>exec, process"]
        WB["🌐 Web<br/>search, fetch"]
    end
    
    subgraph Advanced["Advanced Tools"]
        BR["🖼️ Browser<br/>automate websites"]
        ND["📱 Nodes<br/>device control"]
        AU["⏰ Automation<br/>cron, gateway"]
    end
    
    subgraph Session["Session Tools"]
        SS["🔄 Sessions<br/>list, send, spawn"]
        IM["🖼️ Image<br/>analyze images"]
        MM["🧠 Memory<br/>search, get"]
    end
```

## File System Tools

### `read`
Read file contents. Works with text and images (jpg, png, gif, webp).

```
Agent uses: read path="config.json"
Returns: File contents (truncated to 2000 lines / 50KB)
```

### `write`
Create or overwrite files. Automatically creates parent directories.

```
Agent uses: write path="notes/today.md" content="# Today's Notes\n..."
Returns: Confirmation with bytes written
```

### `edit`
Make precise surgical edits by replacing exact text.

```
Agent uses: edit path="config.json" oldText="port: 3000" newText="port: 8080"
Returns: Success or "no match found"
```

> **Tip:** The agent can read any file you can read. This includes config files, source code, documents, and more. If you're concerned, use sandboxing (covered in Course 2).

## Shell Tools

### `exec`
Run shell commands in the workspace.

```
Agent uses: exec command="git status"
Returns: Command output + exit code
```

Key parameters:
- `timeout` — Kill process after N seconds (default: 1800)
- `yieldMs` — Auto-background after N milliseconds (default: 10000)
- `background` — Run immediately in background
- `elevated` — Run on host, bypassing sandbox (requires allowlist)
- `pty` — Use pseudo-terminal for interactive commands

### `process`
Manage background exec sessions.

Actions:
- `list` — Show running background processes
- `poll` — Get new output from a background process
- `log` — Retrieve process logs
- `write` — Send input to a process
- `kill` — Terminate a process

Example workflow:
```
1. exec command="npm run dev" background=true → Returns sessionId
2. process action="poll" sessionId="abc123" → Returns new output
3. process action="kill" sessionId="abc123" → Terminates
```

> **Warning:** `exec` runs commands as YOUR user with YOUR permissions. The agent can do anything you can do from the terminal. Use allowlists and sandboxing for safety.

## Web Tools

### `web_search`
Search the internet using Brave Search API.

```
Agent uses: web_search query="OpenClaw documentation" count=5
Returns: Titles, URLs, and snippets for top results
```

Configuration:
```json
{
  tools: {
    web: {
      search: {
        enabled: true,
        apiKey: "BSA...",  // Or use BRAVE_API_KEY env var
        maxResults: 5
      }
    }
  }
}
```

> **Tip:** Get a free Brave Search API key at [brave.com/search/api](https://brave.com/search/api). The free tier is generous for personal use.

### `web_fetch`
Fetch and extract readable content from a URL.

```
Agent uses: web_fetch url="https://docs.openclaw.ai/start" extractMode="markdown"
Returns: Clean markdown version of the page content
```

Options:
- `extractMode`: `"markdown"` (default) or `"text"`
- `maxChars`: Truncate long pages

> **Tip:** For JavaScript-heavy sites that don't render well with fetch, use the `browser` tool instead.

## Tool Policies

You can restrict which tools are available:

```json
{
  tools: {
    // Global deny list (deny wins over allow)
    deny: ["exec", "process"],
    
    // Or use profiles
    profile: "coding",  // Preset: fs, runtime, sessions, memory, image
    
    // Or explicit allow list
    allow: ["read", "write", "web_search", "web_fetch"]
  }
}
```

### Tool Profiles

| Profile | Included Tools |
|:--------|:---------------|
| `minimal` | `session_status` only |
| `coding` | fs, runtime, sessions, memory, image |
| `messaging` | messaging, sessions_list/history/send, session_status |
| `full` | Everything (no restrictions) |

### Tool Groups

Use `group:*` in allow/deny lists:

- `group:fs` — `read`, `write`, `edit`, `apply_patch`
- `group:runtime` — `exec`, `bash`, `process`
- `group:web` — `web_search`, `web_fetch`
- `group:sessions` — All session management tools
- `group:memory` — `memory_search`, `memory_get`

Example:
```json
{
  tools: {
    allow: ["group:fs", "group:web"],
    deny: ["group:runtime"]  // No shell access
  }
}
```

---

*Next: Browser, Nodes, and Advanced Tools →*

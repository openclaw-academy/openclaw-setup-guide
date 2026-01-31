# Model Providers — Giving Your Agent a Brain

Your OpenClaw agent needs an AI model to think with. This lesson covers how to configure model providers, set up failover chains, and choose the right model for your needs.

## How Model Auth Works

OpenClaw stores model credentials in **auth profiles** at:

```
~/.openclaw/agents/<agentId>/agent/auth-profiles.json
```

The onboarding wizard creates these for you. You can also manage them via:

```bash
openclaw auth login anthropic     # OAuth flow
openclaw auth login openai        # OAuth flow
openclaw configure --section auth # Interactive setup
```

For API keys, the simplest approach is environment variables:

```bash
# In ~/.openclaw/.env
ANTHROPIC_API_KEY=sk-ant-...
OPENAI_API_KEY=sk-...
GEMINI_API_KEY=AIza...
```

## Setting Your Primary Model

The primary model is what your agent uses for all conversations. Set it in config:

```json
{
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-sonnet-4-5"
      }
    }
  }
}
```

**Model ref format:** Always use `provider/model` (e.g., `anthropic/claude-opus-4-5`, `openai/gpt-5.2`, `google/gemini-3-pro-preview`).

## Configuring the Model Catalog

The `models` section defines which models are available and their aliases:

```json
{
  agents: {
    defaults: {
      models: {
        "anthropic/claude-opus-4-5": { alias: "opus" },
        "anthropic/claude-sonnet-4-5": { alias: "sonnet" },
        "openai/gpt-5.2": { alias: "gpt" },
        "google/gemini-3-pro-preview": { alias: "gemini" }
      },
      model: {
        primary: "anthropic/claude-sonnet-4-5"
      }
    }
  }
}
```

> **Tip:** Aliases let you switch models quickly via chat: `/model opus` switches to Claude Opus. The model catalog also acts as an allowlist — only listed models can be selected with `/model`.

## Failover Chains — Resilience When APIs Go Down

APIs fail. Set up fallback models so your agent keeps working:

```json
{
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-sonnet-4-5",
        fallbacks: [
          "openai/gpt-5.2",
          "google/gemini-3-pro-preview"
        ]
      }
    }
  }
}
```

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    A["Request"] --> B["Claude Sonnet 4.5"]
    B -->|"❌ API error"| C["GPT-5.2"]
    C -->|"❌ API error"| D["Gemini 3 Pro"]
    D -->|"❌ All failed"| E["Error returned"]
    
    B -->|"✅ Success"| F["Response"]
    C -->|"✅ Success"| F
    D -->|"✅ Success"| F
    
    style F fill:#22c55e,color:#fff
    style E fill:#ef4444,color:#fff
```

## Popular Provider Configurations

### Anthropic (Claude)

```json
{
  agents: {
    defaults: {
      model: { primary: "anthropic/claude-sonnet-4-5" },
      models: {
        "anthropic/claude-opus-4-5": { alias: "opus" },
        "anthropic/claude-sonnet-4-5": { alias: "sonnet" }
      }
    }
  }
}
```

Auth: Set `ANTHROPIC_API_KEY` or use `openclaw auth login anthropic` for OAuth.

### OpenAI (GPT)

```json
{
  agents: {
    defaults: {
      model: { primary: "openai/gpt-5.2" },
      models: {
        "openai/gpt-5.2": { alias: "gpt" },
        "openai/gpt-5-mini": { alias: "gpt-mini" }
      }
    }
  }
}
```

Auth: Set `OPENAI_API_KEY` or use `openclaw auth login openai`.

### OpenRouter (Many Models)

OpenRouter gives you access to dozens of models through one API key:

```json
{
  agents: {
    defaults: {
      model: { primary: "openrouter/anthropic/claude-sonnet-4-5" },
      models: {
        "openrouter/anthropic/claude-sonnet-4-5": { alias: "sonnet" },
        "openrouter/deepseek/deepseek-r1:free": { alias: "deepseek" }
      }
    }
  }
}
```

Auth: Set `OPENROUTER_API_KEY` in your environment.

> **Tip:** OpenRouter has free-tier models. Great for experimentation: `openrouter/deepseek/deepseek-r1:free`.

### Custom / Local Models

For local models (LM Studio, Ollama, etc.) or custom endpoints:

```json
{
  models: {
    mode: "merge",
    providers: {
      "local-llm": {
        baseUrl: "http://localhost:4000/v1",
        apiKey: "local-key",
        api: "openai-completions",
        models: [{
          id: "llama-3.1-8b",
          name: "Llama 3.1 8B",
          reasoning: false,
          input: ["text"],
          contextWindow: 128000,
          maxTokens: 32000
        }]
      }
    }
  },
  agents: {
    defaults: {
      model: { primary: "local-llm/llama-3.1-8b" },
      models: { "local-llm/llama-3.1-8b": {} }
    }
  }
}
```

## Image Model Configuration

By default, OpenClaw uses your primary model for image understanding. If your primary model doesn't support images, configure a dedicated image model:

```json
{
  agents: {
    defaults: {
      imageModel: {
        primary: "openai/gpt-4o",
        fallbacks: ["google/gemini-3-flash-preview"]
      }
    }
  }
}
```

## Thinking Mode

Some models support "thinking" (extended reasoning). Configure the default:

```json
{
  agents: {
    defaults: {
      thinkingDefault: "low"  // off | low | high
    }
  }
}
```

You can also toggle thinking per-session via `/reasoning on`, `/reasoning off`, or `/reasoning high`.

## Sub-Agent Models

If you use sub-agents (background tasks), you can set a cheaper model for those:

```json
{
  agents: {
    defaults: {
      subagents: {
        model: "anthropic/claude-sonnet-4-5"
      }
    }
  }
}
```

## Checking Your Model Configuration

Verify your model setup:

```bash
# Check what models are available
openclaw models list

# Check auth status
openclaw status --all
```

> **Important:** If `openclaw health` shows "no auth configured," the agent won't be able to respond. Go back and set up at least one model provider's API key or OAuth credentials.

---

*Next: Authentication and Access Control →*

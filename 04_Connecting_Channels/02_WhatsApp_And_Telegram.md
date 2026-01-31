# WhatsApp and Telegram Setup

These are the two most popular channels for OpenClaw. WhatsApp is the most-used but requires QR pairing. Telegram is the easiest to set up.

## WhatsApp Setup

WhatsApp uses Baileys (a web client library) and requires a QR code scan to link as a "Linked Device."

### Step 1: Run the Channel Login

```bash
openclaw channels login
```

This displays a QR code in your terminal.

### Step 2: Scan the QR Code

1. Open WhatsApp on your phone
2. Go to **Settings → Linked Devices**
3. Tap **Link a Device**
4. Scan the QR code displayed in your terminal

> **Warning:** This uses one of your WhatsApp linked device slots (max 4). The session persists until you unlink it from your phone.

### Step 3: Configure WhatsApp

Add WhatsApp config to `~/.openclaw/openclaw.json`:

```json5
{
  channels: {
    whatsapp: {
      dmPolicy: "pairing",
      allowFrom: ["+15555550123"],  // Your number in E.164 format
      groups: {
        "*": { requireMention: true }  // Only respond when @mentioned
      }
    }
  }
}
```

### Step 4: Verify

```bash
openclaw health
```

You should see WhatsApp listed as "connected."

### WhatsApp-Specific Settings

```json5
{
  channels: {
    whatsapp: {
      sendReadReceipts: true,    // Blue ticks on read messages
      textChunkLimit: 4000,      // Max chars per message
      mediaMaxMb: 50             // Max inbound media size
    }
  }
}
```

### Self-Chat Mode

A useful trick: include your **own** phone number in `allowFrom` to enable self-chat mode. Messages from your own number are treated as commands, and native @mentions in groups are ignored (only text patterns trigger).

```json5
{
  channels: {
    whatsapp: {
      allowFrom: ["+15555550123"],  // Your own number = self-chat mode
      groups: { "*": { requireMention: true } }
    }
  },
  agents: {
    list: [{
      id: "main",
      groupChat: {
        mentionPatterns: ["@mybot", "hey bot"]  // Only these trigger responses
      }
    }]
  }
}
```

### Multi-Account WhatsApp

Run multiple WhatsApp accounts:

```json5
{
  channels: {
    whatsapp: {
      accounts: {
        personal: {},
        business: {}
      }
    }
  }
}
```

Each account needs its own QR scan and gets separate credentials under `~/.openclaw/credentials/whatsapp/<accountId>/`.

---

## Telegram Setup

Telegram uses the Bot API and is the simplest channel to configure.

### Step 1: Create a Bot

1. Open Telegram and search for **@BotFather**
2. Send `/newbot`
3. Follow the prompts to name your bot
4. Copy the **bot token** BotFather gives you (looks like `123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11`)

### Step 2: Configure Telegram

Add the token to your config:

```json5
{
  channels: {
    telegram: {
      botToken: "123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11",
      dmPolicy: "pairing",
      allowFrom: ["tg:123456789"],  // Your Telegram user ID
      groups: {
        "*": { requireMention: true }
      }
    }
  }
}
```

Or use an environment variable:

```bash
# In ~/.openclaw/.env
TELEGRAM_BOT_TOKEN=123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11
```

> **Tip:** Find your Telegram user ID by messaging @userinfobot or @raw_data_bot on Telegram.

### Step 3: Start and Test

Restart the Gateway to pick up the new config:

```bash
openclaw gateway restart
```

Then DM your bot on Telegram. Your first message will return a pairing code (if using `pairing` policy). Approve it:

```bash
openclaw pairing list telegram
openclaw pairing approve telegram <code>
```

### Telegram-Specific Features

Telegram supports rich formatting and features that WhatsApp doesn't:

```json5
{
  channels: {
    telegram: {
      replyToMode: "first",         // Reply to the triggering message
      linkPreview: true,            // Show URL previews
      historyLimit: 50,             // Group message context
      reactionNotifications: "own", // Notify on reactions to bot messages
      customCommands: [             // Bot menu commands
        { command: "backup", description: "Git backup" },
        { command: "generate", description: "Create an image" }
      ]
    }
  }
}
```

### Telegram Group Setup

Adding your bot to a Telegram group:

1. Add the bot to the group
2. The bot needs to be an admin to see messages (or enable "group privacy" mode off via BotFather: `/setprivacy` → Disable)
3. Configure the group in your config:

```json5
{
  channels: {
    telegram: {
      groups: {
        "-1001234567890": {           // Group ID
          requireMention: false,       // Respond to all messages
          allowFrom: ["@admin"],       // Only respond to this user
          systemPrompt: "Keep answers brief."
        }
      }
    }
  }
}
```

> **Tip:** To find a Telegram group ID, add @raw_data_bot to the group and it will show the group ID.

## Common Issues

### WhatsApp: "Connection closed" or frequent disconnects

- Check your internet connection
- Ensure only one Gateway is running (one WhatsApp session per host)
- Check if the linked device is still active on your phone

### Telegram: Bot doesn't respond

- Verify the bot token is correct
- Check if pairing approval is needed: `openclaw pairing list telegram`
- Ensure the bot has permission to read messages in groups

### Both: Messages are delayed

- Check Gateway health: `openclaw health`
- Check model provider status — if the AI is slow, responses are slow
- Look at logs: `openclaw logs --tail 50`

---

*Next: Discord, Slack, and Other Channels →*

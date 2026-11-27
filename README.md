# VeyCall MCP server

Let your AI assistant (Claude, Cursor, Codex and any other MCP client) set up and run your [VeyCall](https://veycall.com) account for you.

VeyCall gives a business an AI agent that answers its customers by voice and chat - on the website, by phone, WhatsApp, Telegram and more - books appointments and follows up. With this server, you can simply ask your assistant:

- "Create an agent for my bakery from poilane.com, in French, and show me the draft first."
- "We're closed on December 25 and open 9 to 18 on Saturdays from now on."
- "What questions did customers ask this week that the agent couldn't answer? Here are the answers."
- "List the leads from yesterday and summarize the conversations."

It's free for every VeyCall customer. All you need is an API key.

## Connect

- **Address:** `https://mcp.veycall.com` (Streamable HTTP)
- **Sign-in:** `Authorization: Bearer YOUR_API_KEY`

Create the key in the VeyCall dashboard, under **Integrations > AI assistants**.

### Claude Code

```bash
claude mcp add --transport http veycall https://mcp.veycall.com \
  --header "Authorization: Bearer YOUR_API_KEY"
```

### Cursor

Add to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "veycall": {
      "url": "https://mcp.veycall.com",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

### Codex

Add to `~/.codex/config.toml`:

```toml
[mcp_servers.veycall]
url = "https://mcp.veycall.com"
bearer_token_env_var = "VEYCALL_API_KEY"
```

Then set `export VEYCALL_API_KEY=YOUR_API_KEY`.

### Claude Desktop

Add to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "veycall": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.veycall.com", "--header", "Authorization: Bearer YOUR_API_KEY"]
    }
  }
}
```

### Other clients

Any client that supports remote MCP servers over Streamable HTTP with a custom header works the same way.

## Tools

| Tool | What it does |
| --- | --- |
| `get_account` | Your organization: name, time zone, credit and what is activated |
| `list_agents` / `get_agent` | Your agents and their settings |
| `draft_agent_from_website` | Reads your website and drafts an agent (nothing is created yet) |
| `create_agent` | Creates an agent, optionally with web pages as knowledge |
| `update_agent` | Changes name, language, greeting, voice, tones, goal or time zone, or pauses it |
| `set_opening_hours` | Weekly hours and closures |
| `set_automatic_messages` | Appointment reminders, follow-ups and review requests (customers can reply STOP) |
| `publish_agent` | Puts the agent live |
| `get_website_snippet` | The code to add the agent to your website |
| `list_voices` | Voices available for a language |
| `add_knowledge` / `list_knowledge` / `delete_knowledge` | What the agent knows: pages, text, FAQ |
| `list_unanswered_questions` / `answer_question` | Questions the agent couldn't answer, and teaching it the answer |
| `list_leads` | Contacts the agent collected |
| `list_conversations` / `get_conversation` | Conversations and their messages |
| `get_analytics` | Conversations, leads, conversion rate and peak hours over a period |

## Safety

- **The key's limits:** it acts only on your organization, with the same checks and limits as the dashboard.
- **Out of reach:** billing, team members, API keys, deleting agents and webhooks can't be used from the assistant.
- **Hints for your assistant:**
  - read-only tools are marked as such;
  - `delete_knowledge` is marked destructive, so your assistant asks before using it.
- **Revoking access:** delete the key in the dashboard at any time.

## Links

- [Setup guide](https://veycall.com/docs/ai-assistants)
- [VeyCall](https://veycall.com)

This repository holds the documentation and the [MCP Registry](https://registry.modelcontextprotocol.io) entry (`server.json`). The server itself runs at `https://mcp.veycall.com`.

## License

MIT

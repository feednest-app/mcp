# FeedNest MCP Server

> The news reader your AI can read.

**[FeedNest](https://www.feednest.com)** is a news reader for the websites, blogs, podcasts and YouTube channels you choose. Claude, ChatGPT and other AI assistants can read it too, so you can ask them what's new in your sources.

This MCP server connects your AI assistant to your feeds, articles, highlights, notes and tags: **Claude**, **ChatGPT**, **Codex**, **Grok**, **Mistral Vibe**, **Grok Build**, **Devin Desktop**, **Antigravity CLI**, **Cline**, **n8n**, **Gemini CLI** and any other MCP client. In most of them you sign in with your FeedNest account, on every plan, with no API key to create.

<a href="https://www.feednest.com"><img src="https://img.shields.io/badge/feednest.com-Visit-orange?style=flat-square" alt="Website"></a>
<a href="https://docs.feednest.com"><img src="https://img.shields.io/badge/docs-feednest.com-blue?style=flat-square" alt="Docs"></a>

---

## What Your AI Can Do

Just ask. Your AI handles the rest.

- **Morning briefings** - Wake up to a summary of everything that happened overnight across your feeds
- **Compare coverage** - See how different sources report the same story, side by side
- **Spot recurring themes** - See which topics keep coming up across your sources
- **Deep-dive any topic** - Get a comprehensive synthesis from every source you follow
- **Track developing stories** - Follow a narrative as it evolves across all your feeds
- **Instant search** - Find any article across all your sources in seconds
- **Highlights and notes** - Save what matters and annotate with your own thoughts

---

## Quick Start

All you need is a [FeedNest](https://www.feednest.com) account, on any plan, and the server's address:

```
https://mcp.feednest.com
```

Your assistant opens FeedNest in the browser: log in and allow access. The consent screen may note that the app registered automatically, which is normal when you started the sign-in yourself.

On Free, your assistant can read your feeds and articles, up to 20 requests an hour. Plus and Pro also let it save, tag, highlight, take notes and mark articles as read. See [Plans](#plans).

| App | Sign in with your account | API key (Pro) |
|-----|---------------------------|---------------|
| [ChatGPT](#chatgpt) | Yes | In the Responses API |
| [Codex](#codex) | Yes | Yes |
| [Claude](#claude) and Claude Code | Yes | Yes |
| [Grok](#grok-xai) | Yes | In the xAI API |
| [Mistral Vibe](#mistral-vibe-formerly-le-chat), formerly Le Chat | Yes | Yes |
| [Grok Build](#grok-build-formerly-cursor), formerly Cursor | Yes | Yes |
| [Devin Desktop](#devin-desktop-formerly-windsurf), formerly Windsurf | Yes | Yes |
| [Antigravity CLI](#antigravity-cli) | Yes | Yes |
| [Cline](#cline) | Yes | Yes |
| [n8n](#n8n) | Yes | Yes |
| [Gemini CLI](#gemini-cli) | No | Yes |
| [Any other MCP client](#any-other-mcp-client) | If it supports OAuth | Yes |

The full guides, with troubleshooting, are on [docs.feednest.com](https://docs.feednest.com).

### ChatGPT

#### Plugin directory (recommended)

FeedNest is listed in the plugin directory that ChatGPT and Codex share.

1. Open [FeedNest in ChatGPT's plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6aeb8b3f4bb0819182d16c4bef63d466), or search for **FeedNest** in the **Plugins** tab
2. Install the plugin, log in to FeedNest, and authorize

No API key needed. The [plugin](./packages/codex-plugin) also brings a skill that tells ChatGPT how to use the tools well.

To add FeedNest by URL instead, on the ChatGPT plans that offer Developer Mode, create a connector with the URL `https://mcp.feednest.com`.

#### Responses API

Include FeedNest as an MCP tool in your API request:

```json
{
  "type": "mcp",
  "server_url": "https://mcp.feednest.com",
  "server_label": "feednest",
  "authorization": "fn_live_YOUR_API_KEY"
}
```

### Codex

#### Plugin directory (recommended)

Codex uses the same plugin directory as ChatGPT. In the ChatGPT desktop app, open the **Plugins** tab, search for **FeedNest** and install it, or start from [FeedNest's page in the directory](https://chatgpt.com/plugins/plugin_asdk_app_6aeb8b3f4bb0819182d16c4bef63d466). Then log in to FeedNest and authorize: there is no API key to create.

To install the plugin from this repository, see [Local Installation](./packages/codex-plugin#local-installation) in the plugin's README.

#### Codex CLI

```bash
codex mcp add feednest --url https://mcp.feednest.com
codex mcp login feednest
```

Your browser opens FeedNest: log in and allow access.

To use an API key instead, add this to `~/.codex/config.toml` and set `FEEDNEST_API_KEY` in your shell:

```toml
[mcp_servers.feednest]
url = "https://mcp.feednest.com"
bearer_token_env_var = "FEEDNEST_API_KEY"
```

### Claude

#### Connectors directory (recommended)

FeedNest is listed in Claude's connectors directory.

1. Open [claude.ai/directory/feednest](https://claude.ai/directory/feednest), or search for **FeedNest** in **Customize → Connectors**
2. Click **Connect to Claude**, log in to FeedNest, and authorize

No API key needed, and the connector follows your Claude account to Claude Desktop and the mobile apps.

To add it by URL instead, add a custom connector in **Customize → Connectors** with the URL `https://mcp.feednest.com` and leave OAuth Client ID and Secret empty.

#### Claude Code and Cowork: plugin (recommended)

The [Claude plugin](./packages/claude-plugin) brings the FeedNest server, a skill that tells Claude how to use the tools well, and four commands: `/feednest:briefing`, `/feednest:research`, `/feednest:compare` and `/feednest:weekly-review`. It signs in with OAuth, so it works on every FeedNest plan.

```
/plugin marketplace add feednest-app/mcp
/plugin install feednest@feednest
```

Then run `/mcp`, pick **feednest** and sign in: your browser opens the FeedNest sign-in and consent screen. From a terminal, `claude plugin install feednest --marketplace feednest-app/mcp` does both steps at once.

In Cowork and Claude chat, add FeedNest from Claude's plugin directory, or open **Customize → Plugins → Add → Add marketplace**, enter `https://github.com/feednest-app/mcp` and install **FeedNest**. Then connect FeedNest from the plugin's **Connectors** tab.

#### Claude Code without the plugin

```bash
claude mcp add --transport http --scope user feednest https://mcp.feednest.com
```

Then run `/mcp`, pick **feednest** and sign in, or run `claude mcp login feednest` in a terminal. `--scope user` makes FeedNest available in all your projects.

For scripts that run unattended, pass an API key:

```bash
claude mcp add --transport http --scope user feednest https://mcp.feednest.com \
  --header "Authorization: Bearer fn_live_YOUR_API_KEY"
```

#### Claude Desktop config file (requires bridge)

The directory connector above already works in Claude Desktop. To configure FeedNest in `claude_desktop_config.json` instead, which only runs stdio servers, use the `mcp-remote` bridge:

```json
{
  "mcpServers": {
    "feednest": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote",
        "https://mcp.feednest.com",
        "--header", "Authorization:${AUTH_HEADER}"
      ],
      "env": {
        "AUTH_HEADER": "Bearer fn_live_YOUR_API_KEY"
      }
    }
  }
}
```

Config path: `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS), `%APPDATA%\Claude\claude_desktop_config.json` (Windows), or `~/.config/Claude/claude_desktop_config.json` (Linux).

### Grok (xAI)

#### grok.com and the Grok apps

1. Go to [grok.com/connectors](https://grok.com/connectors), scroll to the end of the list and click **Add a custom connector**
2. Set **Name** to `FeedNest` and **Server URL** to `https://mcp.feednest.com`, leave **Headers** empty and click **Add MCP**
3. Log in to FeedNest and allow access

On Grok Business and Enterprise, a team admin first adds the connector in the cloud console.

#### xAI API

For your own code, with a FeedNest API key:

```bash
curl https://api.grok.com/v1/responses \
  -H "Authorization: Bearer $XAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "grok-4.7",
    "tools": [{
      "type": "mcp",
      "server_url": "https://mcp.feednest.com",
      "server_label": "feednest",
      "authorization": "Bearer fn_live_YOUR_API_KEY"
    }],
    "input": "What are my unread articles?"
  }'
```

### Mistral Vibe (formerly Le Chat)

1. In [Vibe](https://chat.mistral.ai), open **Context → Connectors** in the sidebar
2. Click **New connector → Add custom connector**. Set **Server** to `https://mcp.feednest.com` and **Title** to `FeedNest`, and leave **Authentication Method** on **OAuth2.1**
3. Click **Add connector**, log in to FeedNest and allow access

To use an API key instead, set **Authentication Method** to **Custom**, **Header name** to `Authorization` and the value to `Bearer fn_live_YOUR_API_KEY`.

### Grok Build (formerly Cursor)

Add to `~/.cursor/mcp.json` for every project, or `.cursor/mcp.json` for one project. The files keep the name they had in Cursor.

```json
{
  "mcpServers": {
    "feednest": {
      "url": "https://mcp.feednest.com"
    }
  }
}
```

Then open **Customize → MCPs** and click **Sign In** next to FeedNest.

In the terminal, run `grok mcp add --transport http feednest https://mcp.feednest.com`, start `grok`, type `/mcps`, select feednest and press `i` to sign in.

> **Note:** Do not add a `"type"` field: Grok Build detects the transport from `"url"`.

### Devin Desktop (formerly Windsurf)

Add to `~/.config/devin/mcp_config.json` (macOS and Linux) or `%APPDATA%\devin\mcp_config.json` (Windows):

```json
{
  "mcpServers": {
    "feednest": {
      "url": "https://mcp.feednest.com",
      "transport": "http"
    }
  }
}
```

Then open **Customizations → MCPs**, pick **This computer**, click **Refresh**, open **feednest** and click **Connect**.

In the terminal, `devin mcp add -s user feednest https://mcp.feednest.com` adds FeedNest and opens the sign-in.

### Antigravity CLI

Add to `~/.gemini/config/mcp_config.json` for every project, or `.agents/mcp_config.json` for one project:

```json
{
  "mcpServers": {
    "feednest": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.feednest.com"]
    }
  }
}
```

Restart Antigravity CLI and sign in when your browser opens FeedNest. The consent screen names the app **MCP CLI Proxy**, which is the [mcp-remote](https://github.com/geelen/mcp-remote) bridge.

### Cline

1. In the Cline panel, click **MCP Servers**, then open the **Remote Servers** tab
2. Set **Server Name** to `feednest`, **Server URL** to `https://mcp.feednest.com` and **Transport Type** to **Streamable HTTP**, then click **Add Server**
3. Log in to FeedNest and allow access

The same server in Cline's settings file:

```json
{
  "mcpServers": {
    "feednest": {
      "type": "streamableHttp",
      "url": "https://mcp.feednest.com"
    }
  }
}
```

> **Important:** Keep `"type": "streamableHttp"`. Without it Cline uses the older SSE transport, and neither the sign-in nor an API key works.

In the Cline CLI, run `cline mcp add feednest https://mcp.feednest.com --transport http`, then `cline mcp` and choose **Authorize OAuth** for feednest.

### n8n

1. On your **AI Agent** node, click the **+** under **Tool** and add an **MCP Client Tool** node
2. Set **Endpoint** to `https://mcp.feednest.com`, **Server Transport** to **HTTP Streamable** and **Authentication** to **MCP OAuth2**
3. Create the credential: turn on **Register Client Automatically**, set **Server URL** to `https://mcp.feednest.com`, leave **Resource URL** empty and click **Connect**
4. Log in to FeedNest and allow access

To use an API key instead, set **Authentication** to **Bearer Auth** and paste the key as the token.

### Gemini CLI

Gemini CLI takes an API key. Google moved free, Google AI Pro and Ultra accounts to [Antigravity CLI](#antigravity-cli), where you can sign in.

Add to `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "feednest": {
      "httpUrl": "https://mcp.feednest.com",
      "headers": {
        "Authorization": "Bearer fn_live_YOUR_API_KEY"
      }
    }
  }
}
```

> **Note:** Gemini CLI uses `"httpUrl"`, not `"url"`, which it reserves for the SSE transport.

### Any other MCP client

Any client that supports Streamable HTTP can connect. If it can sign in to remote servers, the address is all it needs:

```json
{
  "mcpServers": {
    "feednest": {
      "url": "https://mcp.feednest.com"
    }
  }
}
```

If your client only runs local (stdio) servers, use the [mcp-remote](https://github.com/geelen/mcp-remote) bridge, which opens the sign-in for you. The configuration is the one shown for [Antigravity CLI](#antigravity-cli).

### With an API key

An API key suits scripts that run unattended, machines without a browser and clients that cannot sign in. It needs FeedNest Pro: create one in **Settings → Developer API**, then send it as a header with every request:

```json
{
  "mcpServers": {
    "feednest": {
      "url": "https://mcp.feednest.com",
      "headers": {
        "Authorization": "Bearer fn_live_YOUR_API_KEY"
      }
    }
  }
}
```

In Grok Build, Devin Desktop and Cline, add the same `headers` to the configuration shown above. Antigravity CLI takes `"serverUrl"` in place of `"url"`.

---

## Tools (25)

### Articles

| Tool | Description | Key Parameters |
|------|-------------|----------------|
| `get_articles` | List articles with title, source, date, and summary preview. Views: newsfeed, by-feed, by-folder, by-tag, tagged, highlighted, noted. | `view`\*, `feed_id`, `folder_id`, `tag_id`, `limit`, `query`, `sort`, `unread_only`, `date_from`, `date_to`, `count_only` |
| `get_article` | Get full article content including highlights, notes, and reading time. | `article_id`\* |
| `extract_article` | Fetch full content from the original URL when RSS truncated it. | `article_id`\* |

### Read Status

| Tool | Description | Key Parameters |
|------|-------------|----------------|
| `mark_as_read` | Mark an article as read. | `article_id`\* |
| `mark_as_unread` | Mark an article as unread. | `article_id`\* |
| `mark_all_as_read` | Mark all articles as read, optionally filtered by feed or folder. | `feed_id`, `folder_id` |

### Saving

| Tool | Description | Key Parameters |
|------|-------------|----------------|
| `save_article` | Save an article for later reading. | `article_id`\* |
| `unsave_article` | Remove an article from saved items. | `article_id`\* |
| `save_url` | Save an external URL for later reading. | `url`\* |
| `get_saved` | List saved articles with search, date filtering, and sorting. | `limit`, `query`, `sort`, `date_from`, `date_to` |

### Feeds & Structure

| Tool | Description | Key Parameters |
|------|-------------|----------------|
| `get_feeds` | List subscribed feeds with unread counts. Search by name. | `folder_id`, `query`, `limit` |
| `get_folders` | List all feed folders with feed counts. | - |
| `get_tags` | List all tags with article counts. | - |

### Tagging

| Tool | Description | Key Parameters |
|------|-------------|----------------|
| `create_tag` | Create a new tag for categorizing articles. | `name`\*, `color` |
| `delete_tag` | Delete a tag by ID. | `tag_id`\* |
| `tag_article` | Add or remove a tag on an article. | `article_id`\*, `tag_id`\*, `action`\* (`add`/`remove`) |

### Highlights

| Tool | Description | Key Parameters |
|------|-------------|----------------|
| `get_highlights` | Get all text highlights from an article. | `article_id`\* |
| `add_highlight` | Highlight a text passage. The text must exist exactly in the article. | `article_id`\*, `text`\*, `color` |
| `remove_highlight` | Remove a highlight from an article. | `article_id`\*, `highlight_id`\* |

### Notes

| Tool | Description | Key Parameters |
|------|-------------|----------------|
| `get_notes` | Get the note on an article. | `article_id`\* |
| `add_note` | Add or update a note on an article. | `article_id`\*, `content`\* |
| `delete_note` | Delete a note from an article. | `article_id`\* |

### History

| Tool | Description | Key Parameters |
|------|-------------|----------------|
| `get_recently_read` | Get recently opened articles. Supports search and date filtering. | `limit`, `since`, `date_to`, `query`, `sort` |

### Output Feeds

| Tool | Description | Key Parameters |
|------|-------------|----------------|
| `get_output_feeds` | List public RSS output feeds created by the user. | - |

### AI

`text_to_speech` is not exposed by the hosted MCP server: it generates audio with
an AI model, which the Claude connectors directory does not allow. Reading articles
aloud stays available in the FeedNest app and through the OpenClaw plugin.

### Stats

| Tool | Description | Key Parameters |
|------|-------------|----------------|
| `get_stats` | Reading streak, articles read today, reading time, total feeds, unread count, saved count. | - |

\* = required parameter

---

## Example Conversation

```
You: "What's happening in AI today?"

ChatGPT: "Based on your tech feeds, here are today's 3 biggest stories:

1. OpenAI announced GPT-5, covered first in your Hacker News feed
2. EU AI Act enforcement begins, mentioned across 4 of your sources
3. Google published new Gemini research, from your AI folder

Want me to summarize any of them?"
```

### More things you can ask

- *"Give me a morning briefing from my feeds"*
- *"Compare how Bloomberg and Reuters covered this story"*
- *"What did I read yesterday?"*
- *"Save this article and highlight the key findings"*
- *"Tag all AI-related articles with 'Machine Learning'"*
- *"How's my reading streak going?"*

---

## Authentication

### Sign in with your account (OAuth 2.1)

The server supports OAuth 2.1 with PKCE, and clients register on their own. They find the sign-in from this address:

```
https://mcp.feednest.com/.well-known/oauth-protected-resource
```

You can see the apps you connected, and disconnect them, in [Settings → Connected Apps](https://www.feednest.com/dashboard/settings/connected-apps).

### API key (Pro)

Create a key in **Settings → Developer API**. Keys start with `fn_live_` followed by 32 hex characters.

```
Authorization: Bearer fn_live_YOUR_API_KEY
```

### Plans

Signing in with your account works on every FeedNest plan. API keys need Pro.

| | Free | Plus | Pro |
|---|---|---|---|
| Read feeds, folders, articles, saved articles, tags, reading history and output feeds | Yes | Yes | Yes |
| An article's highlights | Yes | Yes | Yes |
| Notes, the `highlighted` and `noted` views, reading statistics | No | Yes | Yes |
| Changes: mark as read, save, tag, highlight, take notes, load an article's full text | No | Yes | Yes |
| Date filters (`date_from`, `date_to`, `since`) | No | No | Yes |
| Requests an hour | 20 tool calls | 1,000 | 1,000 |
| API keys | No | No | Yes |

A connected app picks up a plan change at its next token refresh, within an hour, or right away when you reconnect FeedNest.

### Scopes

| Scope | Access |
|-------|--------|
| `read` | All read-only tools (get_articles, get_feeds, get_stats, etc.) |
| `write` | All mutation tools (mark_as_read, save_article, add_highlight, etc.) |
| `ai` | No MCP tool at the moment (see AI above) |

---

## You Stay in Control

- **You choose what's visible** - Pick exactly which feeds, folders, and actions your AI can access
- **Encrypted and verified** - Every request is secured so no one else can reach your data
- **Built-in usage limits** - 1,000 requests an hour (20 tool calls on Free), so your account stays protected
- **Revoke access instantly** - One click from your dashboard

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "Bearer token required" | Sign in again from your app. With an API key, check that the `Authorization` header is set correctly |
| "Invalid API key format" | Key must start with `fn_live_` followed by 32 hex characters |
| "Invalid or revoked API key" | Regenerate from Settings → Developer API |
| "API access requires a Pro subscription" | API keys need Pro. Upgrade at [feednest.com](https://www.feednest.com/#pricing), or sign in with your account instead, which works on every plan |
| "...included in FeedNest Plus and Pro" | The account is on the Free plan, where apps can read feeds, articles, saved articles, tags and highlights but not change anything. After upgrading, reconnect FeedNest so the app gets the new plan. See [Plans](#plans) |
| "Filtering by date is included in FeedNest Pro" | Date filters need Pro. Without them, articles still come newest first |
| "...includes 20 requests an hour from AI assistants" | The Free plan's hourly allowance is used up. Try again after the wait the message gives |
| "Rate limit reached" | Wait a few minutes and retry |
| "Insufficient scope" | Your API key doesn't have the required scope |
| Tools not appearing | Restart your AI client after changing MCP configuration |

---

## Packages

This repository is a monorepo containing the client libraries and plugins for the FeedNest MCP server.

| Package | npm | Description |
|---------|-----|-------------|
| [`@feednest/sdk`](./packages/sdk) | [![npm](https://img.shields.io/npm/v/@feednest/sdk?style=flat-square)](https://www.npmjs.com/package/@feednest/sdk) | TypeScript SDK: typed HTTP client for the FeedNest API v1 |
| [`@feednest/openclaw`](./packages/openclaw-plugin) | [![npm](https://img.shields.io/npm/v/@feednest/openclaw?style=flat-square)](https://www.npmjs.com/package/@feednest/openclaw) | OpenClaw plugin: 26 agent tools for AI assistants |
| [Codex plugin](./packages/codex-plugin) | - | Plugin for ChatGPT and Codex: skills and an MCP config that signs in with OAuth |
| [Claude plugin](./packages/claude-plugin) | - | Plugin for Claude Code and Cowork: the MCP server with OAuth, the same skill, and four commands (briefing, research, compare, weekly review) |
| [`@feednest/shared-tool-defs`](./packages/shared-tool-defs) | private | Shared Zod schemas and text formatters (bundled into the plugin) |

### Development

```bash
npm install
npm run build    # Build all packages (sdk → shared-tool-defs → openclaw-plugin)
npm test         # Run all tests, including the Codex and Claude plugin checks
npm run type-check
npm run pack:codex-plugin   # ZIP of the Codex plugin for platform.openai.com/plugins
```

---

## Links

- [FeedNest](https://www.feednest.com) - the app
- [Documentation](https://docs.feednest.com) - full docs with setup guides per platform
- [Integrations](https://www.feednest.com/integrations) - see all AI integrations
- [Privacy policy](https://www.feednest.com/privacy) and [terms](https://www.feednest.com/terms)
- [Support](https://www.feednest.com/contact)

## License

MIT

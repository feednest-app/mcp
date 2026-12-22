# @feednest/openclaw

OpenClaw plugin for [FeedNest](https://feednest.com): the news reader your AI can read, on WhatsApp, Telegram, Slack, and every channel you use. Articles, highlights, notes, tags, and audio from the sources you trust.

## Prerequisites

- [OpenClaw](https://github.com/openclaw/openclaw) installed
- A FeedNest account with a **Pro subscription** ($19.99/mo)
- A FeedNest API key (get one at **Settings → Developer API** on feednest.com)

## Installation

```bash
openclaw plugins install @feednest/openclaw
```

This installs the plugin from ClawHub. To install it from npm instead:

```bash
openclaw plugins install npm:@feednest/openclaw
```

## Configuration

Add your API key to the plugin's entry in your OpenClaw config:

```json5
{
  plugins: {
    entries: {
      feednest: {
        config: {
          apiKey: "fn_live_..."
        }
      }
    }
  }
}
```

Works with OpenClaw 2026.10.34 and later.

## Tools

All tools use the `feednest_` prefix. The reading tools are required; the writing and audio tools are optional. Which ones an agent can use depends on its tool profile (`tools.profile`):

- `full`, the profile OpenClaw's setup picks: every FeedNest tool, the optional ones included.
- No profile set: the reading tools. Add the others as shown in [Enabling tools](#enabling-tools).
- `minimal`, `coding` or `messaging`: no FeedNest tool until you add them as shown in [Enabling tools](#enabling-tools).

### Reading

| Tool | Description |
|------|-------------|
| `feednest_get_articles` | List articles by view (newsfeed, by-feed, by-folder, by-tag, tagged, highlighted, noted) |
| `feednest_get_article` | Get full article detail with content, highlights, and notes |
| `feednest_get_saved` | List saved articles |
| `feednest_get_feeds` | List subscribed feeds with unread counts |
| `feednest_get_folders` | List feed folders |
| `feednest_get_tags` | List user tags with article counts |
| `feednest_get_highlights` | Get highlights from an article |
| `feednest_get_notes` | Get the note on an article |
| `feednest_get_recently_read` | Get recently read articles |
| `feednest_get_output_feeds` | List public RSS output feeds |
| `feednest_get_stats` | Reading statistics (streak, time, unread count) |

### Writing (optional)

| Tool | Description |
|------|-------------|
| `feednest_extract_article` | Load full content from the original URL |
| `feednest_mark_as_read` | Mark an article as read |
| `feednest_mark_as_unread` | Mark an article as unread |
| `feednest_mark_all_as_read` | Mark all articles as read (optionally by feed/folder) |
| `feednest_save_article` | Save an article for later |
| `feednest_unsave_article` | Remove from saved |
| `feednest_save_url` | Save an external URL |
| `feednest_create_tag` | Create a new tag |
| `feednest_delete_tag` | Delete a tag |
| `feednest_tag_article` | Add or remove a tag on an article |
| `feednest_add_highlight` | Highlight a text passage |
| `feednest_remove_highlight` | Remove a highlight |
| `feednest_add_note` | Add or update a note |
| `feednest_delete_note` | Delete a note |

### AI (optional)

| Tool | Description |
|------|-------------|
| `feednest_text_to_speech` | Generate audio from an article |

### Enabling tools

Add the plugin ID, or single tool names, to `tools.alsoAllow` in your OpenClaw config:

```json5
{
  tools: {
    alsoAllow: [
      "feednest", // every FeedNest tool
      // or one at a time:
      // "feednest_save_article",
      // "feednest_text_to_speech",
    ],
  },
}
```

For one agent only, put the same list in `agents.entries.<agent id>.tools.alsoAllow`. If that place already has an `allow` list, add the names to `allow` instead: OpenClaw refuses `allow` and `alsoAllow` side by side. Keep in mind that `allow` alone is the whole list of tools the agent may use.

## Example Prompts

- "What's new in my feeds?" → `feednest_get_articles` (newsfeed, unread)
- "Summarize this article" → `feednest_get_article` → agent summarizes the content directly
- "Save this link" → `feednest_save_url`
- "Tag today's articles" → `feednest_get_articles` → analyze → `feednest_create_tag` / `feednest_tag_article`
- "My reading stats" → `feednest_get_stats`

## Troubleshooting

| Error | Solution |
|-------|----------|
| "API key is required" | Add `apiKey` under `plugins.entries.feednest.config` in your OpenClaw config |
| "Authentication failed" | Check that your API key is valid and starts with `fn_live_` |
| "This feature requires a FeedNest Pro subscription" | Upgrade to Pro at [feednest.com](https://www.feednest.com/#pricing) |
| "Too many requests" | Wait a moment: the limit is 1,000 requests an hour |
| The agent sees no FeedNest tools | Check its tool profile and add `feednest` to `tools.alsoAllow` (see [Enabling tools](#enabling-tools)) |

## Links

- [FeedNest](https://www.feednest.com)
- [Documentation](https://docs.feednest.com)
- [AI Integrations](https://www.feednest.com/integrations)

## License

MIT

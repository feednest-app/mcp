# FeedNest Plugin for Claude

> Your sources. Not the whole web. Ask Claude about your feeds: it already knows.

**FeedNest** is a news reader built around the sources you choose: the blogs you trust, the publications you follow, the experts you believe in. This plugin connects Claude Code and Cowork to your FeedNest account, so Claude answers from your feeds instead of the open web.

It bundles:

- **The FeedNest connection**: FeedNest's remote MCP server, with its 25 tools for articles, feeds, folders, saved articles, highlights, notes and tags.
- **A skill** that tells Claude which tool fits which request and how to keep the number of calls low.
- **Four commands**:
  - `/feednest:briefing`: what's new in your feeds, grouped by topic;
  - `/feednest:research <topic>`: a topic researched across your sources, every claim cited;
  - `/feednest:compare [story]`: how different sources covered the same story;
  - `/feednest:weekly-review`: your week of reading, and what you missed.

## Prerequisites

A FeedNest account on any plan. You sign in with it when the plugin connects (OAuth), so there is no API key to create.

| Plan | What the plugin can do |
|------|------------------------|
| Free | Read feeds, folders, articles, saved articles, tags and highlights, up to 20 tool calls an hour. Nothing can be changed. |
| Plus | Everything in Free, plus notes, reading stats, full article text, and every write: save, tag, highlight, mark as read. |
| Pro | Everything in Plus, plus date filters. |

## Getting started

Add FeedNest from Claude's plugin directory, in Claude Code, Cowork or Claude chat. When the plugin connects, sign in with your FeedNest account and allow access on the consent screen. The repository's README also tells how to add the plugin from this repository's marketplace.

If you also connected FeedNest from Claude's connectors directory, you still get one set of FeedNest tools, not two: the plugin uses the same server.

## Usage

- `/feednest:briefing`
- `/feednest:briefing folder Markets, last two days`
- `/feednest:research the EU AI Act and small companies`
- `/feednest:compare the latest Apple event`
- `/feednest:weekly-review folder Tech`

Or just ask: "What have my sources published about the election this week?", "Compare how my sources covered the latest Apple event", "Highlight the key passages of this article".

## Troubleshooting

| Message or symptom | Solution |
|--------------------|----------|
| The FeedNest tools are missing | Open `/mcp` and sign in to **feednest** |
| "... is included in FeedNest Plus and Pro" | The connection is on the Free plan. After a plan change, reconnect FeedNest from `/mcp` |
| "... 20 requests an hour from AI assistants, and they are used up" | The Free plan's hourly allowance. Try again after the time in the message |
| "Rate limit reached" | Wait a few minutes: the server allows 1,000 requests an hour |

## More

The plugin's page in Claude's directory links FeedNest's documentation, privacy policy, terms and support. The same links are in the repository's README.

## License

MIT

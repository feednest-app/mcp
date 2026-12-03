# Changelog

## 0.1.6

### Fixed

- The plugin finds the API key where OpenClaw keeps a plugin's settings,
  `plugins.entries.feednest.config.apiKey`. Up to 0.1.5 it looked at the top
  level of the OpenClaw config, which takes no `apiKey`, so it never found the
  key and stopped at "FeedNest API key is required".
- OpenClaw registers the 26 tools. `openclaw.plugin.json` lists them in
  `contracts.tools`: OpenClaw refuses a tool the list does not name, and with
  no list, as in 0.1.5, it refuses every one ("plugin must declare
  contracts.tools before registering agent tools"). So even with the key found,
  0.1.5 would have loaded no tools. A test keeps the list equal to the tools
  the plugin registers.
- The README shows the key under `plugins.entries.feednest.config` and turns
  tools on with `tools.alsoAllow`: OpenClaw no longer accepts the old
  `agents.list` example. It says which tools each tool profile gives an agent
  (`full`, the profile OpenClaw's setup picks, gives all of them) and how to
  install from npm (`npm:@feednest/openclaw`).

Checked on OpenClaw 2026.12.1: installed from the packed archive with the key
under `plugins.entries.feednest.config`, `openclaw plugins doctor` reports no
error for 0.1.6, while 0.1.5 stops at "FeedNest API key is required".

### Added

- `openclaw.compat.pluginApi` (`>=2026.10.34`) and
  `openclaw.build.openclawVersion` (`2026.12.1`) in `package.json`, which
  ClawHub requires to publish a code plugin.

## 0.1.5

### Fixed

- Tool calls reach FeedNest with the API key. The plugin now needs
  `@feednest/sdk@^0.1.3`, which sends requests to `https://www.feednest.com`.
  Earlier SDK versions sent them to `https://feednest.com`, whose redirect to
  www drops the `Authorization` header, so tool calls failed with 401
  `UNAUTHORIZED`.

## 0.1.4

### Changed

- The package description, `openclaw.plugin.json`, `clawhub.json`, the README
  and the opening of SKILL.md describe FeedNest with its slogan, "the news
  reader your AI can read", and its definition, instead of "Your sources
  inside your AI" and a comparison with other assistants.

## 0.1.3

### Fixed

- OpenClaw loads the plugin's skill. SKILL.md had no frontmatter, and
  OpenClaw skips a skill without a `description`, so since 0.1.0 agents never
  saw its guidance: how to read a truncated article, when to confirm, how to
  build a daily recap. It now starts with `name` and `description`, and a test
  checks every skill the manifest lists.

### Changed

- Bundles `@feednest/shared-tool-defs@0.1.4`:
  - `feednest_get_article` and `feednest_extract_article` say when an article
    is only the publisher's free preview of a paid article: the full article is
    on the publisher's site, for subscribers, and extracting it again gives the
    same preview.
  - Tool descriptions only describe the tool (shared-tool-defs 0.1.3).
    `feednest_mark_all_as_read` no longer tells the agent to ask for
    confirmation, and `feednest_get_article` and `feednest_extract_article` no
    longer point at each other: that guidance is in SKILL.md.
- SKILL.md: reading an article now says not to extract a publisher's free
  preview again.
- README: the upgrade link points at the pricing section of feednest.com.
- `openclaw.plugin.json` and `clawhub.json` carry the package version.

## 0.1.2

### Fixed

- `formatArticleList` (via the bundled `@feednest/shared-tool-defs@0.1.1`) now exposes ISO `published_at` per article. Lets agents paginate reliably through large folders and feeds using the keyset cursor.

## 0.1.1

### Fixed

- Updated package description, README, and SKILL.md to align with brand positioning
- Updated openclaw.plugin.json description
- Fixed openclaw.extensions path to point to built output
- Removed broken repository link from package metadata
- Added homepage link to integrations page

## 0.1.0

Initial release.

- 26 agent tools mapped 1:1 to FeedNest MCP/API tools
- Read articles from websites, podcasts, YouTube, and Google News
- Manage highlights, notes, tags, save links, generate audio
- SKILL.md with tool guidance for AI agents
- Read-only tools enabled by default; write/AI tools are optional

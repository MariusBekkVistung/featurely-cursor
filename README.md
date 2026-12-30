# Pullwish for Cursor

Official Cursor plugin for [Pullwish](https://www.pullwish.com) (formerly Featurely) — customer feedback, feature management, error tracking, AI Workflow, translations, and site operations.

The plugin connects Cursor and Claude Code to your Pullwish workspace over MCP (OAuth) and ships skills, commands, and SDK docs so the agent can query live product data and install Pullwish packages correctly.

## Install

Install the plugin from this repository:

```bash
git clone https://github.com/MariusBekkVistung/featurely-cursor.git
```

Then add it as a local plugin from **Cursor Settings → Plugins → Add from repo**, or copy the clone into `~/.cursor/plugins/local/featurely`.

> The plugin package identifier remains `featurely` for install compatibility until the Cursor Marketplace listing is live.

## What you get

### MCP

| Server | Transport | Purpose |
|--------|-----------|---------|
| `featurely` | HTTP `https://www.pullwish.com/api/mcp` | Live product data for granted projects (per-project or all current & future projects). OAuth 2.1. |
| `featurely-docs` | `npx -y @pullwish/mcp@latest` | Accurate SDK docs for every `@pullwish/*` package. |

`https://featurely.no/api/mcp` and `https://www.featurely.no/api/mcp` remain supported alternate endpoints for the hosted MCP server.

Auth for the product server is OAuth. On the Pullwish Authorize page you can grant **Read only** or **Read & write** **per project**, or enable **All current & future projects** to cover existing and newly created projects automatically. Memory scopes (`memory:read`, `memory:write`) are opt-in. Revoke or edit anytime in Pullwish → **Settings → Connected Apps**.

Never put API keys in this repo. Client SDK keys live in the app's `.env.local` (`NEXT_PUBLIC_PULLWISH_API_KEY`, `NEXT_PUBLIC_PULLWISH_PROJECT_ID`; legacy `NEXT_PUBLIC_FEATURELY_*` variables still work as a fallback).

### Skills

| Skill | When |
|-------|------|
| `featurely` | Live product data + mandatory start/fix/ship lifecycle |
| `featurely-sdk-docs` | Look up SDK APIs through the docs MCP |
| `featurely-cli` | `npx @pullwish/cli@latest init` |
| `featurely-error-tracker` | Crash reporting SDK (`@pullwish/error-tracker`) |
| `featurely-feature-reporter` | In-app feedback widget (`@pullwish/feature-reporter`) |
| `featurely-site-manager` | Flags, maintenance, banners, analytics (`@pullwish/site-manager`) |
| `featurely-i18n` | Translations (`@pullwish/i18n`) |
| `featurely-logger` | Structured logs (`@pullwish/logger`) |

### Commands

| Command | What it does |
|---------|----------------|
| `/featurely-projects` | List granted projects and per-project scopes |
| `/featurely` | Product health snapshot for **one** project |
| `/featurely-inbox` | Active errors + open board bugs |
| `/featurely-next` | What to build next from votes, bugs, errors, tasks, roadmap |
| `/featurely-tasks` | Internal tasks for one project |
| `/featurely-ship` | Mark done/resolved, post a note, publish changelog |
| `/featurely-init` | Add Pullwish SDKs to this repo |

Name a project in chat (for example, `Triager Pullwish-prosjektet`) — the agent matches it via `list_projects`. You do not need to paste an id.

### Agent

`featurely-triage` — reads live Pullwish data for one project, recommends what to build or fix, and keeps records in sync when work starts or ships.

## Hosted Pullwish MCP tools

Always call `list_projects` first (no params). It returns name, `projectId`, and scopes for each accessible project. Pass that `projectId` on every subsequent project-scoped tool. Never guess an id.

Reads are rate-limited (100 / 5 min per connection); writes (60 / 5 min) also count against the project owner's plan quota.

See [skills/featurely/tools.md](skills/featurely/tools.md) for the full argument reference for all **43** hosted MCP tools:

- **Read (15)**: `list_projects`, `list_features`, `list_bugs`, `get_feature`, `list_errors`, `get_error`, `get_roadmap`, `get_changelog`, `list_comments`, `get_feature_votes`, `list_tasks`, `list_event_logs`, `get_project_analytics`, `list_workflow_statuses`, `list_releases`
- **Write (9)**: `create_feature`, `update_feature_status`, `post_status_message`, `publish_changelog`, `unpublish_changelog`, `update_error`, `post_comment`, `create_task`, `update_task_status`
- **AI Workflow (12)**: `get_ai_workflow_context` *(recommended first call)*, `get_workflow_memory`, `upsert_workflow_memory`, `get_decisions`, `list_open_decisions`, `create_decision`, `list_plans`, `create_plan`, `update_plan_phase`, `get_designs`, `upload_design`, `update_design`
- **Translations (2)**: `list_translation_keys`, `upsert_translation_keys`
- **Project memory (1)**: `add_memory` *(opt-in `memory:write` + `ai_memory_v1`)*
- **Blog admin, platform only (4)**: `list_blog_posts`, `get_blog_post`, `create_blog_post`, `update_blog_post` *(`blog:write` + live superadmin check)*

Call `list_workflow_statuses` before setting a status. Use `list_releases` when drafting changelog copy.

Lifecycle (mandatory when the user asks you to work on an item):

1. Start → in-progress / investigating + a status note
2. Progress notes as you go
3. Ship → done / resolved + success note + published changelog (features/bugs only)

Board bugs (`list_bugs`) are kanban items. SDK error reports are `list_errors`.

## SDK docs MCP tools (`@pullwish/mcp`)

`list_packages`, `get_package_docs`, `get_installation_guide`, `get_api_reference`, `get_code_examples`

Packages: `error-tracker`, `feature-reporter`, `site-manager`, `i18n`, `logger` (`@pullwish/*`).

## Local development

```bash
node scripts/validate.mjs
```

Requires Node.js 18+. The validator checks `plugin.json`, `mcp.json`, logos, and frontmatter on skills, rules, agents, and commands.

## Docs

- Product: https://www.pullwish.com
- API & SDKs: https://docs.pullwish.com
- Hosted MCP guide: https://docs.pullwish.com/docs/mcp
- Publish a Cursor plugin: https://cursor.com/docs/reference/plugins

## License

MIT

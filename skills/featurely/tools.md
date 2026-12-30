# Pullwish MCP tools

Product data lives on the hosted Pullwish MCP server (`https://www.pullwish.com/api/mcp`; configured under the existing server key `featurely` for install compatibility). `https://featurely.no/api/mcp` and `https://www.featurely.no/api/mcp` remain supported alternate endpoints.
SDK documentation lives on the docs MCP server (`npx -y @pullwish/mcp@latest`; configured under `featurely-docs` for compatibility, or `pullwish-docs` in standalone editor configs).

## Always call first: `list_projects`

No parameters. Returns every project this connection can access, with its **name**, `projectId`, and exact **scopes** granted on that project.

Use this to get real project IDs — **never guess one**. Never read IDs from `.env`, the repo, or memory.

1. Match the name the user said (e.g. “Pullwish”) to a returned project.
2. If the grant has **exactly one** project, use it and say the name once.
3. If several are granted and none was named, list `projectId` + `name` + scopes and **stop** (except `list_open_decisions`, which may omit `projectId` to list across all accessible projects).
4. Pass that `projectId` on every subsequent project-scoped tool. Do not fan out the same fetch across every project.

Access can be granted **per project** (**Read only** or **Read & write**) or across **All current & future projects** on the OAuth consent page. Every tool call is checked against that project's scopes. A project not in the grant, or a missing scope, returns a clear error — do not retry with a guessed id.

Reads: 100 / 5 min per connection. Writes: 60 / 5 min, and they count against the project owner's plan quota.

## Scopes

Checked **on that specific project**. If a tool fails, name the exact permission:

| Scope | Used by |
|-------|---------|
| none (valid grant) | `list_projects` |
| `features:read` | `list_features`, `get_feature`, `get_roadmap`, `get_changelog`, `list_comments`, `get_feature_votes`, `list_workflow_statuses` (`feature`), `list_releases`, `get_ai_workflow_context`, `get_workflow_memory`, `get_decisions`, `list_open_decisions`, `list_plans`, `get_designs` |
| `features:write` | `create_feature` (`feature`), `update_feature_status` (`feature`), `post_status_message` (`feature`), `publish_changelog` (`feature`), `unpublish_changelog` (`feature`), `post_comment` (`feature`), `upsert_workflow_memory`, `create_decision`, `create_plan`, `update_plan_phase`, `upload_design`, `update_design` |
| `bugs:read` | `list_bugs`, `list_features` (`type=bug`), `get_feature` (bugs), `list_comments` (bugs), `list_workflow_statuses` (`bug`) |
| `bugs:write` | `create_feature` (`bug`), `update_feature_status` (bugs), `post_status_message` (bugs), `publish_changelog` (bugs), `unpublish_changelog` (bugs), `post_comment` (bugs) |
| `errors:read` | `list_errors`, `get_error`, `list_event_logs` |
| `errors:write` | `update_error` |
| `tasks:read` | `list_tasks` |
| `tasks:write` | `create_task`, `update_task_status` |
| `analytics:read` | `get_project_analytics` |
| `translations:read` | `list_translation_keys` |
| `translations:write` | `upsert_translation_keys` |
| `memory:write` (opt-in + `ai_memory_v1`) | `add_memory` |
| `blog:write` (platform superadmin only) | `list_blog_posts`, `get_blog_post`, `create_blog_post`, `update_blog_post` |

Memory scopes (`memory:read`, `memory:write`) are opt-in and never included in default read/write grants (including "All current & future projects").

## Read — hosted Pullwish MCP (`featurely`)

### `list_projects`

List the Pullwish projects this connection can access, with the scopes granted for each. No parameters.

### `list_features`

List features or bugs tracked for a project, newest first. Scope: `features:read` (or `bugs:read` when `type="bug"`).

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |
| `type` | `"feature"` \| `"bug"` | Optional |
| `status` | string | Optional. Use keys from `list_workflow_statuses` |
| `query` | string | Optional free-text title search |
| `limit` | integer | Optional (1–200) |
| `offset` | integer | Optional (≥ 0). Check `total` and `hasMore` |

### `list_bugs`

List bugs tracked for a project, newest first. Scope: `bugs:read`.

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |
| `status` | string | Optional |
| `limit` | integer | Optional |
| `offset` | integer | Optional. Check `total` and `hasMore` |

### `get_feature`

Get a single feature or bug by id. Scope: `features:read` or `bugs:read`.

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |
| `featureId` | string | Required |

### `list_errors`

List error reports tracked for a project. Scope: `errors:read`.

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |
| `status` | string | Optional. Active inbox = `new` |

### `get_error`

Get a single error report by id. Scope: `errors:read`.

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |
| `errorId` | string | Required |

### `get_roadmap`

Get the feature roadmap for a project. Scope: `features:read`.

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |

### `get_changelog`

Get published changelog entries for a project. Scope: `features:read`.

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |

### `list_comments`

List comments on a feature or bug. Scope: `features:read` or `bugs:read`.

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |
| `featureId` | string | Required |

### `get_feature_votes`

Get the vote count for a feature. Scope: `features:read`.

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |
| `featureId` | string | Required |

### `list_tasks`

List internal tasks tracked for a project. Scope: `tasks:read`.

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |
| `status` | string | Optional |

### `list_event_logs`

Query recent event and error log entries for a project. Scope: `errors:read`. This is the log stream, not the error inbox — use `list_errors` for triage.

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |
| `level` | string | Optional |
| `limit` | integer | Optional |

### `get_project_analytics`

Get aggregated usage (event counts, unique sessions) for a project. Scope: `analytics:read`.

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |
| `days` | integer | Optional window |

Synthesise. Do not dump every row.

### `list_workflow_statuses`

List the valid status keys and labels for features or bugs in a project. Call this **before** `update_feature_status` to avoid guessing a status string. Scope: `features:read` (`feature`) or `bugs:read` (`bug`).

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |
| `type` | `"feature"` \| `"bug"` | Required |

### `list_releases`

List recent releases/deployments for a project — useful context when drafting a changelog entry. Scope: `features:read`.

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |
| `limit` | integer | Optional (1–50) |

## Write — hosted Pullwish MCP (`featurely`)

Need the `:write` counterpart **on that project**. Set `actorName` / `authorName` to `"Cursor"` when the tool accepts it. Writes only for the item the user named. Never bulk-mutate. Never DELETE.

### `create_feature`

Create a feature or bug for a project. Scope: `features:write` (`feature`) or `bugs:write` (`bug`). In the Pullwish platform project (`iGBUmKRzcovPHJAP1Z6Y`), items default to `internal: true`; every other project defaults to `false`.

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |
| `title` | string | Required |
| `description` | string | Required |
| `type` | `"feature"` \| `"bug"` | Optional (default `"feature"`) |
| `status` | string | Optional |
| `internal` | boolean | Optional; overrides default visibility |
| `priority` | `"critical"` \| `"high"` \| `"medium"` \| `"low"` \| `null` | Optional |
| `estimatedEffort` | `"xs"` \| `"s"` \| `"m"` \| `"l"` \| `"xl"` \| `null` | Optional |
| `expectedImpact` | `"low"` \| `"medium"` \| `"high"` \| `"very-high"` \| `null` | Optional |
| `tags` | string[] | Optional (max 20) |
| `segments` | string[] | Optional (max 20) |
| `assignees` | array | Optional (`{ type: "member", userId, name }` or `{ type: "text", name }`) |
| `actorName` | string | Optional |

### `update_feature_status`

Update a feature or bug's status, developer notes, planning metadata, or `internal` flag. Call `list_workflow_statuses` first and use a returned key. Scope: `features:write` (feature) or `bugs:write` (bug).

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |
| `featureId` | string | Required |
| `status` | string | Optional |
| `developerNotes` | string | Optional |
| `appendDeveloperNotes` | boolean | Optional — append instead of overwrite |
| `internal` | boolean | Optional (`true` hides from public board) |
| `priority` | `"critical"` \| `"high"` \| `"medium"` \| `"low"` \| `null` | Optional |
| `estimatedEffort` | `"xs"` \| `"s"` \| `"m"` \| `"l"` \| `"xl"` \| `null` | Optional |
| `expectedImpact` | `"low"` \| `"medium"` \| `"high"` \| `"very-high"` \| `null` | Optional |
| `tags` | string[] | Optional |
| `segments` | string[] | Optional |
| `assignees` | array | Optional |
| `actorName` | string | Optional |

### `post_status_message`

Post a team status update note on a feature or bug timeline (not the public comment thread). Scope: `features:write` (feature) or `bugs:write` (bug).

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |
| `featureId` | string | Required |
| `message` | string | Required |
| `actorName` | string | Optional |

### `publish_changelog`

Publish a changelog entry for a feature or bug. Use `list_releases` for deploy context when drafting `summary`. Scope: `features:write` (feature) or `bugs:write` (bug).

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |
| `featureId` | string | Required |
| `summary` | string | Required |
| `description` | string | Optional |
| `publishedAt` | string | Optional ISO timestamp |

### `unpublish_changelog`

Take a published changelog entry off the public changelog without deleting it or its text (sets `published: false`, so `publish_changelog` can republish it). Scope: `features:write` (feature) or `bugs:write` (bug).

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |
| `featureId` | string | Required |

### `update_error`

Update an error report's status, severity, solution, or archived state. Errors have **no** changelog. Scope: `errors:write`.

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |
| `errorId` | string | Required |
| `status` | `"new"` \| `"triaged"` \| `"investigating"` \| `"resolved"` \| `"closed"` \| `"ignored"` | Optional |
| `severity` | `"low"` \| `"medium"` \| `"high"` \| `"critical"` | Optional |
| `solution` | string | Optional — required when marking resolved |
| `archived` | boolean | Optional |

### `post_comment`

Post a public comment on a feature or bug as the team. Do not use instead of `post_status_message` in the start/fix/ship loop. Scope: `features:write` (feature) or `bugs:write` (bug).

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |
| `featureId` | string | Required |
| `content` | string | Required |
| `authorName` | string | Optional (use `"Cursor"`) |

### `create_task`

Create an internal task for a project. Scope: `tasks:write`. Only when the user asked.

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |
| `title` | string | Required |
| `description` | string | Optional |
| `priority` | `"critical"` \| `"high"` \| `"medium"` \| `"low"` | Optional (default `"medium"`) |
| `assignees` | array | Optional |
| `dueDate` | string \| `null` | Optional (`YYYY-MM-DD` or ISO-8601) |

### `update_task_status`

Update a task's status, priority, assignees, or dueDate. Scope: `tasks:write`.

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |
| `taskId` | string | Required |
| `status` | string | Optional when updating metadata |
| `priority` | `"critical"` \| `"high"` \| `"medium"` \| `"low"` | Optional |
| `assignees` | array | Optional |
| `dueDate` | string \| `null` | Optional (`null` clears) |

## AI Workflow — hosted Pullwish MCP (`featurely`)

Start any non-trivial task or UI build by calling **`get_ai_workflow_context`** first. In one call it returns active Rule Checkboxes, General Rules, Design Rules, matching Feature Guides, Decisions, Plans, and Named Page Designs.

### `get_ai_workflow_context`

Recommended first call when starting any task or UI build. Scope: `features:read`.

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |
| `featureArea` | string | Optional |
| `pageName` | string | Optional |
| `query` | string | Optional |
| `tags` | string[] | Optional |

### `get_workflow_memory`

Read AI Workflow general rules, rule checklists, feature documentation, design rules, and memory boxes. Scope: `features:read`.

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |
| `category` | `"overview"` \| `"architecture"` \| `"conventions"` \| `"rules"` \| `"design"` \| `"feature"` \| `"environment"` \| `"pitfalls"` \| `"handoff"` \| `"general"` | Optional |
| `featureArea` | string | Optional |
| `query` | string | Optional |
| `tags` | string[] | Optional |

### `upsert_workflow_memory`

Create or update an AI Workflow general rule, feature guide, design rule (`boxKey: "design_rules"`), rule checklist (`boxKey: "rule_checklist"`), or memory box. Scope: `features:write`.

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |
| `title` | string | Required |
| `content` | string | Required |
| `boxKey` | string | Optional (e.g. `app_overview`, `rule_checklist`, `design_rules`, `architecture`, `conventions`, `rules`, `environment`, `pitfalls`, `handoff`) |
| `category` | `"overview"` \| `"architecture"` \| `"conventions"` \| `"rules"` \| `"design"` \| `"feature"` \| `"environment"` \| `"pitfalls"` \| `"handoff"` \| `"general"` | Optional |
| `checklist` | array | Optional (`{ id, label, description?, category?, enabled }[]`) |
| `metadata` | object | Optional (`{ featureArea?, scope?, tags? }`) |
| `sortOrder` | integer | Optional |

### `get_decisions`

Search and filter decisions by status, query, metadata tags, `featureArea`, `featureId`, or `taskId`. Scope: `features:read`.

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |
| `status` | `"open"` \| `"answered"` \| `"superseded"` \| `"all"` | Optional |
| `featureArea` | string | Optional |
| `featureId` | string | Optional |
| `taskId` | string | Optional |
| `query` | string | Optional |
| `tags` | string[] | Optional |

### `list_open_decisions`

List open decisions awaiting human input, sorted by `blocksWork` and `deadline`. Omit `projectId` to list across all accessible projects. Scope: `features:read`.

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Optional |

### `create_decision`

Create a decision card for humans (or public voters) to answer. Scope: `features:write`.

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |
| `title` | string | Required |
| `background` | string | Optional |
| `options` | array | Optional |
| `recommendedOptionId` | string | Optional |
| `recommendationRationale` | string | Optional |
| `recommendationConsequence` | string | Optional |
| `blocksWork` | boolean | Optional |
| `deadline` | string | Optional |
| `linkedFeatureId` | string | Optional |
| `linkedTaskId` | string | Optional |
| `metadata` | object | Optional (`{ featureArea?, scope?, tags? }`) |
| `publicVotingEnabled` | boolean | Optional |
| `supersedesDecisionId` | string | Optional |

### `list_plans`

List and search AI Workflow implementation plans. Returns `{ open, finished }`. Scope: `features:read`.

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |
| `status` | `"open"` \| `"finished"` \| `"all"` | Optional |
| `featureId` | string | Optional |
| `featureArea` | string | Optional |
| `query` | string | Optional |
| `tags` | string[] | Optional |

### `create_plan`

Create a multi-phase implementation plan with checklists and metadata in AI Workflow. Scope: `features:write`.

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |
| `title` | string | Required |
| `phases` | array | Required |
| `description` | string | Optional |
| `linkedFeatureId` | string | Optional |
| `linkedTaskId` | string | Optional |
| `metadata` | object | Optional (`{ featureArea?, scope?, priority?, targetRelease?, tags? }`) |

### `update_plan_phase`

Update a phase status, toggle checklist items, append checklist items, append a phase, or update plan metadata. Scope: `features:write`.

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |
| `planId` | string | Required |
| `phaseId` | string | Optional |
| `status` | `"pending"` \| `"in-progress"` \| `"done"` | Optional |
| `checklistUpdates` | array | Optional |
| `addChecklistItems` | array | Optional |
| `addPhase` | object | Optional |
| `metadata` | object | Optional |

### `get_designs`

List and search designs (images and HTML/Tailwind/React code) along with general design rules. Scope: `features:read`.

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |
| `pageName` | string | Optional |
| `featureArea` | string | Optional |
| `query` | string | Optional |
| `tags` | string[] | Optional |
| `includeDesignRules` | boolean | Optional |

### `upload_design`

Create or upload a design using base64 image/PDF, code (HTML, Tailwind CSS, React JSX), or both. Scope: `features:write`.

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |
| `title` | string | Required |
| `designType` | `"image"` \| `"code"` \| `"hybrid"` | Optional |
| `pageName` | string | Optional |
| `description` | string | Optional |
| `codeContent` | string | Optional |
| `codeFormat` | `"html"` \| `"tailwind"` \| `"react"` | Optional |
| `imageData` | string | Optional (base64) |
| `imageMimeType` | `"image/png"` \| `"image/jpeg"` \| `"image/webp"` \| `"image/gif"` \| `"application/pdf"` | Optional |
| `options` | array | Optional |
| `publicVotingEnabled` | boolean | Optional |
| `linkedFeatureId` | string | Optional |
| `linkedTaskId` | string | Optional |
| `metadata` | object | Optional |

### `update_design`

Update a design's code/metadata, add a revision task, or mark a revision task status after addressing feedback. Scope: `features:write`.

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |
| `designId` | string | Required |
| `pageName` | string | Optional |
| `description` | string | Optional |
| `codeContent` | string | Optional |
| `codeFormat` | `"html"` \| `"tailwind"` \| `"react"` | Optional |
| `metadata` | object | Optional |
| `addRevision` | object | Optional |
| `updateRevision` | object | Optional |

## Translations — hosted Pullwish MCP (`featurely`)

### `list_translation_keys`

List translation keys with default text, per-locale translations, and the project's default/supported locales. Scope: `translations:read`.

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |
| `namespace` | string | Optional |
| `query` | string | Optional |
| `missingLocale` | string | Optional |
| `limit` | integer | Optional (max 200) |
| `offset` | integer | Optional |

### `upsert_translation_keys`

Create translation keys and/or add translations in bulk (max 200 keys per call). Existing fields are preserved unless `overwrite: true`. Scope: `translations:write`.

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |
| `keys` | array | Required (`{ key, defaultText, namespace?, category?, translations? }[]`) |
| `overwrite` | boolean | Optional |

## Project memory — hosted Pullwish MCP (`featurely`)

### `add_memory`

Add a structured project memory note for future sessions. Requires opt-in scope **`memory:write`** and the **`ai_memory_v1`** feature flag enabled on the project. For AI Workflow memory boxes (rules, overview, architecture), use `upsert_workflow_memory` instead.

| Argument | Type | Notes |
|----------|------|-------|
| `projectId` | string | Required |
| `type` | `"decision"` \| `"architecture"` \| `"rule"` \| `"preference"` \| `"pitfall"` \| `"handoff"` | Required |
| `title` | string | Required |
| `body` | string | Required |
| `tags` | string[] | Optional |

## Blog admin (platform only) — hosted Pullwish MCP (`featurely`)

These four tools are **platform-only**: they require `blog:write` on the Pullwish platform project **and** the authorizing user must be a platform superadmin (checked live on every request). They are hidden from non-superadmin connections.

### `list_blog_posts`

Platform admin only. List Pullwish blog posts (newest first) with cover, dark cover, `xText`, og, and excerpt fields.

| Argument | Type | Notes |
|----------|------|-------|
| `query` | string | Optional (title or slug) |
| `published` | boolean | Optional |
| `limit` | integer | Optional (1–100) |
| `offset` | integer | Optional |

### `get_blog_post`

Platform admin only. Get one Pullwish blog post by `postId` or `slug`, including content.

| Argument | Type | Notes |
|----------|------|-------|
| `postId` | string | Optional (provide `postId` or `slug`) |
| `slug` | string | Optional |

### `create_blog_post`

Platform admin only (`blog:write`). Create a new Pullwish blog post (defaults to draft unless `published: true`).

| Argument | Type | Notes |
|----------|------|-------|
| `title` | string | Required (1–300) |
| `slug` | string | Required (`^[a-z0-9-]+$`, 1–300) |
| `content` | string | Optional (default `""`) |
| `excerpt` | string \| `null` | Optional (plain text, max 500) |
| `category` | string \| `null` | Optional (max 100) |
| `published` | boolean | Optional |
| `scheduledPublishAt` | string | Optional (ISO-8601 datetime) |
| `coverImageUrl` | string \| `null` | Optional (Pullwish Blob or `/blog/headers/<name>-light\|dark.png`) |
| `coverImageDark` | string \| `null` | Optional |
| `ogImageUrl` | string \| `null` | Optional |
| `xText` | string \| `null` | Optional (plain text, max 280) |
| `metaTitle` | string \| `null` | Optional (max 120) |
| `metaDescription` | string \| `null` | Optional (max 300) |
| `keywords` | string[] | Optional (max 20) |
| `canonicalUrl` | string | Optional (URL) |

### `update_blog_post`

Platform admin only. Update `coverImageUrl`, `coverImageDark`, `ogImageUrl`, `xText`, `excerpt`, `metaTitle`, or `metaDescription` on one blog post. Pass `null` or `""` to clear a field. Cannot publish, unpublish, delete, or edit content.

| Argument | Type | Notes |
|----------|------|-------|
| `postId` | string | Optional (provide `postId` or `slug`) |
| `slug` | string | Optional |
| `coverImageUrl` | string \| `null` | Optional |
| `coverImageDark` | string \| `null` | Optional |
| `ogImageUrl` | string \| `null` | Optional |
| `xText` | string \| `null` | Optional |
| `excerpt` | string \| `null` | Optional |
| `metaTitle` | string \| `null` | Optional |
| `metaDescription` | string \| `null` | Optional |

## Docs — `@pullwish/mcp` (`featurely-docs`)

| Tool | Use |
|------|-----|
| `list_packages` | Discover SDK packages |
| `get_package_docs` | Full docs for one package |
| `get_installation_guide` | Install + quick start |
| `get_api_reference` | Constructor, methods, types |
| `get_code_examples` | React / Next.js / vanilla examples |

`package` is one of: `error-tracker`, `feature-reporter`, `site-manager`, `i18n`, `logger` (`@pullwish/*`).

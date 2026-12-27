---
name: tracecat-mcp
description: Use when an external agent needs to connect to or operate Tracecat through MCP, including workspace discovery, workflows, actions, cases, tables, integrations, agent presets, skills, executions, or safe platform navigation.
---

# Tracecat MCP

Use Tracecat's remote MCP server as the control plane. Discover current workspace state before making changes, preserve revision guards, and load only the domain reference needed for the task.

## Start here

1. Confirm the `tracecat` MCP server is connected. If authentication or endpoint setup fails, read [references/connection.md](references/connection.md).
2. Call `list_workspaces`; never guess a workspace ID from a name or prior session.
3. Read the current object before mutating it. Follow cursors when the matching object may be outside the first page.
4. Choose the narrowest relevant tool family from [references/tool-routing.md](references/tool-routing.md).
5. For writes, reuse the latest returned ID and revision. Validate before publishing or running when the domain supports validation.
6. Re-read the object, or inspect the execution, to verify the outcome.

## Progressive context routing

- Read [references/platform-concepts.md](references/platform-concepts.md) when the user is unfamiliar with drafts, published versions, registry actions, agent presets, or workspace scoping.
- Read [references/tool-routing.md](references/tool-routing.md) when selecting tools across workflows, cases, tables, integrations, agents, or skills.
- To upload or replace a local skill directory, follow the `prepare_skill_upload` tool description: send metadata only, `PUT` each file to its upload URL, then call `complete_skill_upload`. Publish with `publish_skill`; presets pick up the new version without an update.
- Use the `tracecat-automation-best-practices` skill for workflow, table, expression, and agent-preset authoring rules, and `tracecat-slackbot-best-practices` for Slack-facing automations. For product concepts or UI navigation, read [references/platform-concepts.md](references/platform-concepts.md) and the relevant Tracecat documentation. This skill stays responsible for external MCP connection and tool routing; `tracecat-workspace-chat` is the in-product adapter for Workspace Chat.

## Operating rules

- Treat UUIDs, slugs, aliases, and refs as distinct identifiers. Obtain the exact identifier accepted by the next tool.
- Before writing an integration or API step, search `list_actions` with a short product name or
  known namespace. Follow `next_cursor` when needed and inspect candidates with
  `get_action`. Use a matching `tools.*` action first; use `core.http_*` only when none
  fits, and do not make external API calls from `core.script.run_python`.
- Prefer focused patch/edit tools over full replacement for existing objects.
- On a revision conflict, re-read current state and reconcile; do not retry blindly with the new revision.
- Keep drafts and published versions distinct. Publishing or running can affect other users and systems, so do it only when requested or clearly required by the task.
- Inspect secret and integration metadata, but never request, print, or persist secret values in prompts or files.
- Use Tracecat-native expressions and action schemas. Call authoring-context tools instead of inventing action arguments.
- Report validation errors and execution failures with the object ID and the safe, structured error details returned by Tracecat.

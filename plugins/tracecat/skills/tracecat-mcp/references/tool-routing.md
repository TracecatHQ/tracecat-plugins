# Tracecat MCP tool routing

Load the smallest tool family that satisfies the request.

| User intent | Start with | Important follow-up |
| --- | --- | --- |
| Find a workspace | `list_workspaces` | Reuse the exact workspace ID everywhere else |
| Find or inspect workflows | `list_workflows`, `get_workflow` | Use `edit_workflow` for focused changes |
| Author workflow actions | `list_actions`, `get_action`, `list_variables`, `list_secrets_metadata` | `validate_workflow` before publish or run |
| Add or edit `run_if`, `depends_on`, or joins | `get_workflow_graph` | Read each action's `gated_by` before writing a condition |
| Discover an integration action | `list_actions`, `get_action` | Search by product or namespace, follow `next_cursor`, and inspect credentials and schema before choosing `tools.*` over generic HTTP |
| Debug a workflow run | `list_workflow_executions` | `get_workflow_execution` for structured failure details |
| Manage webhook or case triggers | `get_webhook`, `get_case_trigger` | Use the matching update tool after reading current state |
| Build or edit a workflow form | `list_forms`, `get_form` | `update_form` replaces the whole config; read first, and add missing inputs to the workflow before referencing them |
| Manage tables or rows | `list_tables`, `get_table` | Prefer batch row tools for multiple rows |
| Manage cases, tags, fields, or dropdowns | The matching `list_*` tool | Resolve definition IDs before associations or values |
| Inspect variables or secrets | `list_variables`, `list_secrets_metadata` | Work with metadata only; never request secret values |
| Configure an agent preset | `list_agent_models`, `list_mcp_integrations`, `list_oauth_providers` | Use an enabled `model_provider` and `model_name`; inspect integrations and skills before create/update |
| Upload or update a local skill | `list_skills`, then `prepare_skill_upload`, HTTP `PUT` of each file, then `complete_skill_upload` | Metadata only in tool arguments; pass `skill_id` to replace an existing draft, omit it to create — a name collision suffixes the slug rather than failing |
| Read a skill's current files | `get_skill`, or `prepare_skill_download` for the whole draft | `get_skill` without `path` returns the manifest only; never pull file bytes into context |
| Publish a skill and attach it to a preset | `publish_skill`, then `update_agent_preset` | Only published versions attach; re-submit the preset's `skills` bindings so the new version resolves |

## Workflow edit selection

- Use `edit_workflow` with the latest `draft_revision` for focused RFC 6902 changes.
- Use `update_workflow` without `definition_yaml` for metadata-only changes.
- Use inline YAML only for creation or an intentional bulk replacement.
- On a conflict, fetch the new draft and reconcile the patch against it.

## Pagination

Paginated list/search tools return `items`, `next_cursor`, `prev_cursor`, `has_more`, and `has_previous`; `list_agent_models`, `list_mcp_integrations`, and `list_oauth_providers` take no cursor and return every match in one response. Continue with `next_cursor` when a suitable match was not found on the current page. Do not interpret absence from page one as absence from the workspace. `list_actions(search=...)` matches a literal substring, so search a short product or action-name fragment rather than a multi-word request; use `namespace` when the integration slug is known.

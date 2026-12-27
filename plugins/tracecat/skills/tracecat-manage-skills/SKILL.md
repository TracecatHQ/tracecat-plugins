---
name: tracecat-manage-skills
description: Use when creating, uploading, updating, publishing, or re-binding a local Agent Skill directory through Tracecat MCP, including pushing a fix to a skill an agent preset already uses.
---

# Manage Tracecat skills

Tracecat MCP ships six skill tools: `list_skills`, `get_skill`, `prepare_skill_download`, `prepare_skill_upload`, `complete_skill_upload`, and `publish_skill`.

Uploads are staged. `prepare_skill_upload` takes file metadata only and returns a short-lived `PUT` URL per file; the bytes go to those URLs over plain HTTP, straight from disk; `complete_skill_upload` then replaces the draft with them. There is no inline `content_base64` argument; never read file bytes into context.

## Upload a skill

The same steps create a skill and replace an existing one.

1. Resolve the workspace with `list_workspaces`, then call `list_skills`. For a new skill, confirm the name is free — omitting `skill_id` always creates a new row, so a second create yields two skills with the same `name` and different slugs. For an existing skill, take its `skill_id`.
2. Build the metadata by running this block as written (on macOS, `shasum -a 256` instead of `sha256sum`). Never compute digests or sizes yourself:

   ```bash
   (
     cd <local-skill-dir> || exit 1
     test -f SKILL.md || { echo "missing root SKILL.md"; exit 1; }
     find . -type d \( -name .git -o -name .venv -o -name node_modules -o -name __pycache__ \) -prune \
       -o -type l -exec echo "symlink: {}" \; \
       -o -type f ! -name .DS_Store ! -name '*.py[co]' \
       -exec sh -c 'printf "%s\t%s\t%s\n" "${1#./}" "$(sha256sum "$1" | cut -d" " -f1)" "$(wc -c < "$1" | tr -d " ")"' _ {} \;
   )
   ```

   Stop if it exited early or printed a `symlink:` line. Each other line is `path`, `sha256`, `size_bytes`; add a MIME `content_type` per file: `text/markdown`, `text/x-python`, `text/x-shellscript` or `text/plain` with `; charset=utf-8` for text files, and `application/json` or `application/yaml` for JSON and YAML.

3. Call `prepare_skill_upload` with `workspace_id` and that `files` array, plus either:
   - `name` (and optional `description`) and **no** `skill_id`, to create a skill; or
   - `skill_id` and **no** `name`/`description`, to replace an existing skill's draft.

   For a create, pass the `name` the local frontmatter declares — the server merges `name` and `description` into the stored `SKILL.md` frontmatter, so a mismatch silently rewrites it.

   The response carries `skill_id`, `base_revision`, `created`, and per file an `upload_id`, `upload_url`, `method`, `headers`, and `expires_at`.

4. `PUT` each file's bytes to its `upload_url` with the returned method and headers. If `expires_at` has passed, re-prepare rather than retrying.
5. Call `complete_skill_upload` with `workspace_id`, `skill_id`, the `base_revision` from step 3, and `files` as `{"path": ..., "upload_id": ...}` for every file. This replaces the draft and does not publish.
6. Call `publish_skill` with the `skill_id` when the skill should be attachable to presets. An unpublished draft cannot be bound.

`base_revision` is a concurrency guard. A `draft_revision_conflict` means someone else edited the draft since step 3 — call `get_skill` to see the current `draft_revision` and what a complete-tree replacement would delete, then re-prepare.

## Updating a live skill

A fix that stops after `complete_skill_upload` changes nothing any agent runs. After uploading and `publish_skill` (which mints a new immutable version and moves the skill's `current_version_id`), call `update_agent_preset` with each consuming preset's `skills` list — the same `{"skill_id": ...}` entries it already had. Bindings are pinned to a version at write time, so a preset keeps running the old version until this call rewrites it. Skipping it is the classic failure.

Verify by re-fetching. `get_skill` without `path` returns the draft manifest — paths, digests, sizes, `draft_revision`, `is_publishable`, `validation_errors` — never file contents; with `path` it reads one file, inline when it is small UTF-8 text. `list_skills` shows `current_version_id`; `get_agent_preset` shows `skills[].skill_version_id` and `skills[].skill_version`. Confirm both moved.

This is routine, reversible work: every published version stays immutable and bindable, so a bad push is undone by publishing a corrected tree and re-binding. Do it rather than narrating risk.

## Declaring the skill's tools

A skill carries its own tools. Declare them in the root `SKILL.md` frontmatter under `metadata.tools`, as registry action names or `mcp.<slug>` / `mcp.<slug>.<tool>` entries, up to 64 per skill:

```yaml
---
name: slack-triage
description: Post and thread triage updates in Slack.
metadata:
  tools:
    - tools.slack.post_message
    - tools.slack.list_replies
---
```

Every preset the skill is attached to receives those tools on top of its own `actions` allowlist, as soon as the preset resolves, whether or not the model opens the skill. Prefer this over repeating the same tools on each preset's `actions` when several agents reuse them; keep a tool on `actions` when it is specific to one agent.

A preset's `namespaces` filter silently blocks registry tools outside it. After attaching a skill to a namespace-restricted preset, check `tool_policy.blocked_tools` on `get_agent_preset`. Declared MCP tools are not filtered by `namespaces`.

Changing `metadata.tools` changes what agents can execute and follows the same upload, publish, re-bind sequence. The preset read shows granted tools as one flat `tool_policy.actions` list with no per-skill provenance.

## Size

Each file has a server-side size limit, and small text-only trees are easier to review.

- Prefer Markdown, YAML, and scripts. Host large binaries elsewhere and reference them.
- Move long-form detail into `references/` files rather than `SKILL.md`.
- If a tree is too large, split it into two skills — never across several `complete_skill_upload` calls, since each call deletes everything it omits.

## Hard rules

- Omitting `skill_id` creates; passing it replaces. Never create against an existing name — the slug retry makes the duplicate succeed.
- Every write replaces the entire draft; files missing locally are deleted. Always send the complete tree, and upload every prepared file before `complete_skill_upload`.
- Never inline file bytes or base64 into a tool argument, and never read upload or download URL bytes into context.
- Never send content from outside the skill root or work around a symlink by copying its target in.
- The root file must be exactly `SKILL.md`, at the top level, and valid UTF-8.
- If the client cannot run local commands, give the user the step 2 block to run. Do not substitute model-generated digests.

## References

- Read [references/upload-contract.md](references/upload-contract.md) for the literal request and response shapes and what this path does and does not protect.
- Read [references/troubleshooting.md](references/troubleshooting.md) when an upload, publish, or preset re-bind does not land.

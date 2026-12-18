# Secret scanning with betterleaks

`betterleaks` v2 is a secret scanner with built-in rules for cloud keys, tokens, private keys, and
other credentials. It runs offline unless you opt into validation or analysis.

## Scan

```bash
out=/tmp/extract.XXXXXX                                                      # the extraction directory
betterleaks fs --no-banner --log-level error --redact -o - "$out"            # files or directories
betterleaks git --no-banner --log-level error --redact -o - /path/to/repo    # full git history
some-command | betterleaks stdin --no-banner --log-level error --redact -o - # piped text, such as logs
```

- Always pass `--redact`. JSON output returns `{ "findings": [...], "scan": { "state": ... } }`;
  each finding keeps `rule_id`, `location.path`, `location.start_line`, `match.fingerprint`, and
  `match.entropy` (plus `attributes["git.sha"]` for git scans). Pass `--jsonl` for streaming JSONL.
- Exit code 1 means findings, 0 means none. Use `--exit-code 0` when a script should continue.
- Narrow with `--confidence high`, `--isolate-rule <id>` (`-ir`), `--disable-rule <id>` (`-dr`), or
  `--max-target-megabytes 20`.
- Use `--max-archive-depth` and `--max-decode-depth` to control how far it descends into archives
  and encoded content.
- Mask secrets in logs or files before sharing with
  `betterleaks redact --line-buffered --replacement='[REDACTED_{n}]'`.

## Never

- Never pass `-v`/`--validate` or `-a`/`--analyze`, or run `betterleaks validate`, `analyze`,
  `revoke`, `url`, `container`, `github`, `gitlab`, `s3`, or `huggingface` (`hf`). In v2, `-v`
  enables provider credential validation (not verbose output) and sends candidate secrets to
  third-party services; `revoke` attempts to revoke credentials.
- Never pass an untrusted `--config` or `--ignore-file` from the scanned tree (v2 does not
  auto-load configs or ignore files from scan targets or the current directory).
- Never print, store, or forward an unredacted secret. To confirm one is the expected credential
  without revealing it, compare a hash: `printf %s "$CANDIDATE" | sha256sum` (or
  `betterleaks fingerprint`).

## Reporting a leak

Report the `rule_id`, `location.path`, `location.start_line`, `attributes["git.sha"]` (for git
scans), and `match.fingerprint`. Recommend rotating the credential: a secret that reached a file,
log, or commit is exposed even after deletion.

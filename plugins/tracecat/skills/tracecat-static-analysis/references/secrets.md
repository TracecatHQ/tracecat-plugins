# Secret scanning with betterleaks

`betterleaks` is a gitleaks-compatible scanner with built-in rules for cloud keys, tokens,
private keys, and other credentials. It runs offline unless you opt into validation.

## Scan

```bash
out=/tmp/extract.XXXXXX                                             # the extraction directory
betterleaks dir --no-banner --redact -f json -r - "$out"            # files or directories
betterleaks git --no-banner --redact -f json -r - /path/to/repo      # full git history
some-command | betterleaks stdin --no-banner --redact -f json -r -   # piped text, such as logs
```

- Always pass `--redact`. The JSON keeps `RuleID`, `File`, `StartLine`, `Fingerprint`, and
  `Entropy`, which are enough to report and triage a finding.
- Exit code 1 means findings, 0 means none. Use `--exit-code 0` when a script should continue.
- Narrow with `--confidence high`, `--enable-rule <id>`, or `--max-target-megabytes 20`.
- Use `--max-archive-depth` and `--max-decode-depth` to control how far it descends into
  archives and encoded content.

## Never

- Never pass `--validation`, run `betterleaks validate`, or use the `github`, `gitlab`, `s3`, or
  `huggingface` subcommands. They send candidate secrets or requests to third-party services.
- Never use `--unsafe-auto-load-config` on untrusted input: the scanned tree could supply its
  own config and hide its secrets.
- Never print, store, or forward an unredacted secret. To confirm one is the expected
  credential without revealing it, compare a hash:
  `printf %s "$CANDIDATE" | sha256sum`.

## Reporting a leak

Report the rule ID, file, line, commit (for git scans), and fingerprint. Recommend rotating the
credential: a secret that reached a file, log, or commit is exposed even after deletion.

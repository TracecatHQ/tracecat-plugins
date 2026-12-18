# Sandbox tools

Tracecat agent sandboxes and `core.script.run_python` share these command-line tools. Release
binaries are pinned by version and SHA-256 at image build time, and Debian packages are pinned
to exact versions. None of the analysis tools needs the network.

Sandboxes differ slightly by base image. Check with `command -v <tool>` before relying on a
command, and fall back as noted.

## Static analysis

| Command | Version | Use it for |
| --- | --- | --- |
| `rg` | ripgrep 16.0.0 | Fast recursive search, including hidden and binary-aware search |
| `yr` | YARA-X 1.25.0 | YARA rule scans, rule compilation, module dumps (`yr dump`) |
| `betterleaks` | 2.0.3 | Secret and credential detection and redaction in files, directories, git history, stdin |
| `file` | Debian `file` | File type and MIME identification by magic bytes |
| `xxd` | Debian `xxd` | Hex dumps and reversing hex back to bytes |
| `ssdeep` | Debian `ssdeep` | Context-triggered piecewise (fuzzy) hashes and similarity matching |
| `7z` | Debian `7zip` | List, test, and extract zip, 7z, tar, gzip, bzip2, xz, zstd, cab, iso, and more, including password-protected archives. RAR support varies; check `7z i` |

The YARA Forge core ruleset (release 20261129, about 5,000 rules) is at
`/usr/local/share/yara-forge/yara-rules-core.yar`, with a copy precompiled by the bundled `yr` at
`/usr/local/share/yara-forge/yara-rules-core.yarc`. Each source rule set in the file keeps its
upstream license and attribution header.

## Data and scripting

| Command | Use it for |
| --- | --- |
| `python3` | Standard library only: `base64`, `binascii`, `codecs`, `hashlib`, `hmac`, `zlib`, `gzip`, `bz2`, `lzma`, `zipfile`, `tarfile`, `json`, `csv`, `sqlite3`, `ipaddress`, `email`, `urllib.parse` |
| `duckdb` | SQL over CSV, JSON, Parquet, and DuckDB files, with `json`, `inet`, `fts` and `httpfs` preloaded |
| `yq` | mikefarah/yq 4.54.3: query and convert YAML, JSON, XML, TOML, CSV, and TSV |
| `jq` | JSON queries. Missing in some sandboxes; use `yq -p json -o json` instead |
| `openssl` | Digests, HMACs, symmetric decryption, certificate and key inspection |
| `sha256sum`, `sha1sum`, `md5sum`, `b2sum` | File hashes |
| `base64`, `base32`, `basenc`, `od` | Command-line encoding and octal or hex views |
| `tar`, `gzip`, `zcat` | Tarballs and gzip streams. Use `7z` or Python for bzip2, xz, and zstd |
| `iconv` | Character-set conversion, such as UTF-16LE to UTF-8 |
| `grep`, `sed`, `awk`, `sort`, `uniq`, `diff`, `cmp`, `split`, `perl` | Text processing |
| `node`, `npm`, `npx`, `uv`, `uvx` | Runtimes and package runners. They download packages, so they need internet access and are not part of offline analysis |
| `git` | Read local repositories and history |

`strings`, `unzip`, `zip`, `xz`, `bzip2`, `zstd`, and `hexdump` are not installed. Use
`rg -a`, Python, `7z`, or `xxd` instead; [file-triage](file-triage.md) shows the replacements.

## Network-capable commands

`curl`, `wget`, `git`, `ssh`, `ping`, `npx`, `uvx`, and DuckDB's `httpfs` can reach the network
when the sandbox has internet access, which is off by default. Do not point them at indicators
or sample content during analysis: contacting attacker infrastructure tips off the attacker and
can leak data.

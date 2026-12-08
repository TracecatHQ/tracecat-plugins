# File triage

Identify a file before opening it. None of these commands executes the file.

## Identify and hash

```bash
file -b sample.bin                 # human-readable type
file -b --mime-type sample.bin     # MIME type, e.g. application/x-dosexec
stat -c '%s bytes' sample.bin
sha256sum sample.bin
ssdeep -b sample.bin               # fuzzy hash, bare filename
xxd -l 64 sample.bin               # first 64 bytes: magic number and header
```

`file` trusts magic bytes, not the extension. A mismatch between the two, such as an `.pdf` that
is `application/x-dosexec`, is itself a finding.

## Strings without `strings`

```bash
rg -a -o '[[:print:]]{6,}' sample.bin | head -200                 # ASCII strings
python3 - sample.bin <<'PY'
import re, sys
data = open(sys.argv[1], "rb").read()
for m in re.finditer(rb"(?:[\x20-\x7e]\x00){6,}", data):          # UTF-16LE strings
    print(hex(m.start()), m.group().decode("utf-16-le"))
PY
```

Pivot on what you find: `rg -a -o 'https?://[^\s"<>]+'`, IPv4 addresses, registry keys, and
base64 blobs (`[A-Za-z0-9+/]{40,}={0,2}`).

## Archives

Always list and check sizes before extracting, so a zip bomb or path traversal does not hurt the
sandbox. Then extract into a fresh directory per archive, so a later scan cannot attribute an
earlier archive's files to this one.

```bash
7z l -slt sample.zip | rg '^(Path|Size|Encrypted) ='   # names, sizes, encryption
7z t sample.zip                                       # test integrity
out="$(mktemp -d /tmp/extract.XXXXXX)"; echo "$out"
7z x -o"$out" -y sample.zip                           # or, for a password-protected sample,
7z x -pinfected -o"$out" -y sample.zip                # "infected" by malware-sharing convention
```

- Shell variables do not survive between separate commands. Reuse the printed path, and set
  `out=` to it again before the scans below and in the [yara](yara.md) and
  [secrets](secrets.md) references.
- Refuse to extract when the listed total size is far beyond what the task needs.
- Reject entries whose paths start with `/` or contain `..`.
- On sandboxes where `7z` is missing but `7zz` exists, the commands are identical.
- Python's `zipfile` and `tarfile` work too. Use `tarfile.extractall(path, filter="data")`, which
  blocks unsafe paths.

## Fuzzy hashing

```bash
ssdeep -r "$out" > known.ssdeep             # hash a tree
ssdeep -m known.ssdeep -r /tmp/other         # match files against known hashes
ssdeep -d a.bin b.bin                        # compare two files; score 0-100
```

A score above about 60 suggests a shared lineage; below 20 is noise. Similar size and type are
required for meaningful scores.

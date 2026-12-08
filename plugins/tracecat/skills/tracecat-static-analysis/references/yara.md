# YARA with yara-x

`yr` is YARA-X, VirusTotal's Rust rewrite of YARA. It reads classic YARA rules, with a few
stricter syntax checks.

## Scan with the bundled ruleset

```bash
R=/usr/local/share/yara-forge/yara-rules-core.yarc
out=/tmp/extract.XXXXXX                           # the directory mktemp printed at extraction
yr scan -C "$R" sample.bin                        # matching rule names
yr scan -C -m -g "$R" sample.bin                  # with metadata and tags
yr scan -C -o ndjson "$R" sample.bin              # one JSON object per file
yr scan -C -o ndjson -z 52428800 -a 60 -r "$R" "$out"   # recursive, skip >50 MB, 60 s timeout
```

- `-C` loads the precompiled rules, which skips about a second of compilation per run.
- Directories scan only their top level unless you pass `-r`. Put `-r` directly before the rule
  path: it takes an optional depth, so `-r -o ndjson` fails to parse. `-z` takes bytes.
- Use `-m` metadata (author, description, reference, score) to explain a match. Read the rule
  source for its logic: `rg -n -A40 '^rule RULE_NAME' /usr/local/share/yara-forge/yara-rules-core.yar`.
- To show matched strings and offsets, use the source rules and `--print-strings`:
  `yr scan --print-strings -w /usr/local/share/yara-forge/yara-rules-core.yar sample.bin`.
  `-w` hides the ruleset's compilation warnings.

## Write and test your own rule

```bash
cat > /tmp/case.yar <<'YAR'
rule case_dropper_marker
{
    meta:
        description = "Marker string seen in the case's dropper"
    strings:
        $a = "loader_v2" ascii wide
        $b = { 4D 5A 90 00 }
    condition:
        $b at 0 and $a
}
YAR
yr scan --print-strings /tmp/case.yar sample.bin
yr scan -w -r case:/tmp/case.yar forge:/usr/local/share/yara-forge/yara-rules-core.yar "$out"
yr fmt -c /tmp/case.yar                 # exit 1 if the rule needs formatting; drop -c to rewrite it
```

Combine your rule with the bundled source rules by passing several rule paths before the target,
each with a namespace prefix. Compiled `.yarc` rules load alone with `-C` and cannot be mixed
with source rules.

## Inspect structure

`yr dump sample.bin` prints what the YARA modules parse from a file, such as PE imports, sections,
and Authenticode signatures, or ELF and Mach-O headers, without matching any rule. Use
`yr dump -m pe sample.exe` to limit it to one module.

## Interpreting results

- Rule names carry their source, such as `ELASTIC_`, `SIGNATURE_BASE_`, or `CAPE_`. Prefer
  high-score rules and rules whose `description` names a specific family.
- Generic rules (packers, suspicious imports, webshell heuristics) false-positive often. Treat
  them as context.
- The ruleset is a dated snapshot. Absence of a match does not rule out recent malware.

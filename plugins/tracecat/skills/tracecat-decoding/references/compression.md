# Compression

## Streams

A small sample can expand to gigabytes, so cap the output. Do not use the one-shot
`gzip.decompress`, `zlib.decompress`, `bz2.decompress`, or `lzma.decompress` on untrusted data.

```python
import bz2, lzma, zlib
from functools import partial

LIMIT = 64 << 20                       # 64 MiB of output
GZIP_OR_ZLIB = partial(zlib.decompressobj, 47)   # 1f 8b or 78 9c
RAW_DEFLATE = partial(zlib.decompressobj, -15)   # no header
BZIP2 = bz2.BZ2Decompressor                      # BZh
XZ = lzma.LZMADecompressor                       # xz or .lzma

def decompress(data: bytes, new=GZIP_OR_ZLIB) -> bytes:
    """Decode every concatenated member; fail on truncation or more than LIMIT bytes."""
    out = bytearray()
    while True:
        d = new()
        out += d.decompress(data, LIMIT + 1 - len(out))
        if len(out) > LIMIT:
            raise ValueError("output exceeds LIMIT")
        if not d.eof:
            raise ValueError("truncated or corrupt stream")
        data = d.unused_data
        if not data.strip(b"\0"):     # ignore trailing zero padding
            return bytes(out)
```

On the command line, `gzip -dc` and `zcat` handle gzip, and `7z x -so` handles bzip2, xz, and
zstd, which have no standalone commands in the sandbox. Cap their output with `head -c`, and
use `pipefail` so a failed or truncated decode is not reported as success:

```bash
set -o pipefail
7z x -so payload.zst | head -c 67108864 > payload.bin   # nonzero if 7z failed or was cut off
```

Find embedded streams in a larger blob by searching for magic bytes, then decompress from each
offset:

```python
import zlib
for i in range(len(data) - 1):
    if data[i] == 0x78 and data[i + 1] in (0x01, 0x5E, 0x9C, 0xDA):
        try:
            out = zlib.decompressobj().decompress(data[i:], LIMIT)
        except zlib.error:
            continue
        print(hex(i), len(out), out[:60])
```

## Archives

List before you extract, and extract each archive into its own fresh directory.
`$tracecat-static-analysis` covers zip-bomb and path-traversal checks.

```bash
7z l archive.zip
out="$(mktemp -d /tmp/extract.XXXXXX)"
7z x -o"$out" -y archive.zip
# Or, for a password-protected sample or a tarball, into its own "$out":
7z x -pinfected -o"$out" -y sample.zip
tar -tzf archive.tgz; tar -xzf archive.tgz -C "$out"
```

```python
import tarfile, tempfile, zipfile
out = tempfile.mkdtemp(prefix="extract.", dir="/tmp")
zipfile.ZipFile("a.zip").namelist()
zipfile.ZipFile("a.zip").extractall(out, pwd=b"infected")   # ZipCrypto only; use 7z for AES zips
tarfile.open("a.tgz").extractall(out, filter="data")
```

To create an archive, use `tar -czf`, `7z a`, or `7z a -p"$PASSWORD" -mhe=on` for an encrypted
7z with hidden file names.

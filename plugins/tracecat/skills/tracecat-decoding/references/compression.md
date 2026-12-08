# Compression

## Streams

A small sample can expand to gigabytes, so cap the output. Do not use the one-shot
`gzip.decompress`, `zlib.decompress`, `bz2.decompress`, or `lzma.decompress` on untrusted data.

```python
import bz2, lzma, zlib
from functools import partial

LIMIT = 64 << 20                       # 64 MiB of output
CHUNK = 64 << 10
GZIP_OR_ZLIB = partial(zlib.decompressobj, 47)
RAW_DEFLATE = partial(zlib.decompressobj, -15)
BZIP2 = bz2.BZ2Decompressor
XZ = partial(lzma.LZMADecompressor, lzma.FORMAT_XZ)
LZMA_ALONE = partial(lzma.LZMADecompressor, lzma.FORMAT_ALONE)   # .lzma
SINGLE_STREAM = (RAW_DEFLATE, LZMA_ALONE)   # no members or padding to skip

def decompress(data: bytes, new=GZIP_OR_ZLIB) -> bytes:
    """Decode every concatenated gzip, zlib, bzip2, or xz member, skipping NUL padding.

    Raises on truncation, corrupt or trailing input, or more than LIMIT bytes of output.
    """
    view, pos, out, d = memoryview(data), 0, bytearray(), new()
    while True:
        if d.eof:
            pos -= len(d.unused_data)
            if new in SINGLE_STREAM:
                if pos < len(view):
                    raise ValueError(f"{len(view) - pos} trailing bytes at offset {pos}")
                return bytes(out)
            while pos < len(view) and not view[pos]:
                pos += 1
            if pos == len(view):
                return bytes(out)
            d = new()
        elif pos == len(view):
            raise ValueError("truncated or corrupt stream")
        chunk = view[pos : pos + CHUNK]
        pos += len(chunk)
        out += d.decompress(chunk, LIMIT + 1 - len(out))
        if len(out) > LIMIT:
            raise ValueError("output exceeds LIMIT")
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

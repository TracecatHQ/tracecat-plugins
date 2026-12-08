# Compression

## Streams

A small sample can expand to gigabytes, so cap the output. Do not use the one-shot
`gzip.decompress`, `zlib.decompress`, `bz2.decompress`, or `lzma.decompress` on untrusted data.

```python
import bz2, lzma, zlib

LIMIT = 64 << 20                       # 64 MiB of output

def inflate(data: bytes, wbits: int = 47) -> bytes:
    """47: zlib (78 9c) or gzip (1f 8b); -15: raw deflate with no header."""
    d = zlib.decompressobj(wbits)
    out = d.decompress(data, LIMIT)
    if d.unconsumed_tail:
        raise ValueError("output exceeds LIMIT")
    return out

def unpack(data: bytes, d) -> bytes:
    """d is bz2.BZ2Decompressor() for BZh, or lzma.LZMADecompressor() for xz and .lzma."""
    out = d.decompress(data, max_length=LIMIT)
    if not d.eof and len(out) >= LIMIT:
        raise ValueError("output exceeds LIMIT")
    return out
```

On the command line, `gzip -dc` and `zcat` handle gzip, and `7z x -so` handles bzip2, xz, and
zstd, which have no standalone commands in the sandbox. Cap their output with `head -c`:

```bash
7z x -so payload.zst | head -c 67108864 > payload.bin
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

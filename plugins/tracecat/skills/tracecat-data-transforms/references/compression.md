# Compression

## Streams

```python
import bz2, gzip, lzma, zlib

gzip.decompress(data)                  # 1f 8b
zlib.decompress(data)                  # 78 9c, zlib header
zlib.decompress(data, -15)             # raw deflate, no header
zlib.decompress(data, 47)              # auto-detect zlib or gzip
bz2.decompress(data)                   # BZh
lzma.decompress(data)                  # xz or .lzma
```

On the command line, `gzip -dc` and `zcat` handle gzip, and `7z x -so` handles bzip2, xz, and
zstd, which have no standalone commands in the sandbox:

```bash
7z x -so payload.zst > payload.bin
```

Find embedded streams in a larger blob by searching for magic bytes, then decompress from each
offset:

```python
import zlib
for i in range(len(data) - 1):
    if data[i] == 0x78 and data[i + 1] in (0x01, 0x5E, 0x9C, 0xDA):
        try:
            out = zlib.decompressobj().decompress(data[i:])
        except zlib.error:
            continue
        print(hex(i), len(out), out[:60])
```

## Archives

List before you extract and extract into a new directory. `$tracecat-static-analysis` covers
zip-bomb and path-traversal checks.

```bash
7z l archive.zip
7z x -o/tmp/out -y archive.zip
7z x -pinfected -o/tmp/out -y sample.zip   # password-protected sample
tar -tzf archive.tgz; tar -xzf archive.tgz -C /tmp/out
```

```python
import tarfile, zipfile
zipfile.ZipFile("a.zip").namelist()
zipfile.ZipFile("a.zip").extractall("/tmp/out", pwd=b"infected")   # ZipCrypto only; use 7z for AES zips
tarfile.open("a.tgz").extractall("/tmp/out", filter="data")
```

To create an archive, use `tar -czf`, `7z a`, or `7z a -p"$PASSWORD" -mhe=on` for an encrypted
7z with hidden file names.

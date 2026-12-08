# Hashing, XOR, and decryption

## Hashes and HMACs

```bash
sha256sum file.bin; sha1sum file.bin; md5sum file.bin; b2sum file.bin
openssl dgst -sha512 file.bin
openssl dgst -sha256 -hmac "$KEY" file.bin
```

```python
import hashlib, hmac, zlib
hashlib.sha256(data).hexdigest()
hashlib.sha3_256(data).hexdigest()
hashlib.blake2b(data).hexdigest()
hmac.new(key, data, "sha256").hexdigest()
format(zlib.crc32(data), "08x")
hashlib.pbkdf2_hmac("sha256", password, salt, 100_000)
hashlib.scrypt(password, salt=salt, n=2**14, r=8, p=1)
```

## XOR and simple ciphers

Malware often hides strings or payloads with single-byte or repeating-key XOR.

```python
from itertools import cycle

def xor(data: bytes, key: bytes) -> bytes:
    return bytes(b ^ k for b, k in zip(data, cycle(key)))

# Brute-force a single-byte key, keeping printable candidates.
for k in range(256):
    out = xor(data, bytes([k]))
    if sum(32 <= c < 127 or c in (9, 10, 13) for c in out) > 0.9 * len(out):
        print(k, out[:80])
```

If you know part of the plaintext, such as `MZ` or `http`, XOR it against the ciphertext at that
offset to recover the key bytes directly. ROT13 and Caesar shifts are `codecs.decode(s, "rot13")`
or a `str.maketrans` table.

RC4 keys in malware configs are often 5 to 32 bytes, so decrypt them in Python rather than with
`openssl enc -rc4`, which only takes 16-byte keys:

```python
def rc4(key: bytes, data: bytes) -> bytes:
    s = list(range(256))
    j = 0
    for i in range(256):
        j = (j + s[i] + key[i % len(key)]) % 256
        s[i], s[j] = s[j], s[i]
    out = bytearray()
    i = j = 0
    for b in data:
        i = (i + 1) % 256
        j = (j + s[i]) % 256
        s[i], s[j] = s[j], s[i]
        out.append(b ^ s[(s[i] + s[j]) % 256])
    return bytes(out)
```

## Entropy

```python
import math
from collections import Counter

def entropy(data: bytes) -> float:
    counts = Counter(data)
    return -sum(c / len(data) * math.log2(c / len(data)) for c in counts.values())
```

## Decryption with openssl

The Python standard library has no AES, so use the `openssl` CLI. Pass keys and IVs as hex, and
keep them out of command output and reports.

```bash
# AES-256-CBC with a raw key and IV
openssl enc -d -aes-256-cbc -K "$KEY_HEX" -iv "$IV_HEX" -in enc.bin -out dec.bin
# AES-128-ECB, no IV
openssl enc -d -aes-128-ecb -K "$KEY_HEX" -in enc.bin -out dec.bin
# AES-256-CTR
openssl enc -d -aes-256-ctr -K "$KEY_HEX" -iv "$IV_HEX" -in enc.bin -out dec.bin
# Password-based output that starts with "Salted__". The header does not record how the key
# was derived, so try these in order: -pbkdf2 with its default 10,000 iterations, -pbkdf2 with
# the sender's -iter if known, then the legacy derivation (sha256 since OpenSSL 1.1.0, md5 before).
openssl enc -d -aes-256-cbc -pbkdf2 -pass env:PASSWORD -in enc.bin -out dec.bin
openssl enc -d -aes-256-cbc -pbkdf2 -iter "$ITER" -pass env:PASSWORD -in enc.bin -out dec.bin
openssl enc -d -aes-256-cbc -md sha256 -pass env:PASSWORD -in enc.bin -out dec.bin
openssl enc -d -aes-256-cbc -md md5 -pass env:PASSWORD -in enc.bin -out dec.bin
# RC4 with a 16-byte key needs the legacy provider; use the Python rc4 above for other lengths
openssl enc -d -rc4 -K "$KEY_HEX" -provider legacy -provider default -in enc.bin -out dec.bin
```

- `-K` must be the cipher's full key length in hex: 64 characters for AES-256, 32 for AES-128
  and `-rc4`. A shorter key is zero-padded with only a "hex string is too short" warning, and
  the output is garbage.
- A "bad decrypt" error usually means the wrong key, IV, mode, or padding. Try `-nopad` to see
  the raw output.
- `openssl enc` does not support AES-GCM. If you need it, say so rather than improvising.
- Pass passwords with `-pass env:NAME` or `-pass file:path`, never on the command line.

## Certificates and keys

```bash
openssl x509 -in cert.pem -noout -subject -issuer -dates -fingerprint -sha256
openssl x509 -in cert.der -inform der -noout -text
openssl crl2pkcs7 -nocrl -certfile chain.pem | openssl pkcs7 -print_certs -noout
openssl pkey -in key.pem -pubout -noout -text_pub    # public part only
openssl asn1parse -in blob.der -inform der           # any DER structure
```

For Authenticode signatures inside PE files, use `yr dump -m pe sample.exe` from
`$tracecat-static-analysis`.

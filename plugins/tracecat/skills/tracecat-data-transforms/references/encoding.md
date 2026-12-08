# Encoding

## Command line

```bash
printf %s 'aGVsbG8=' | base64 -d              # base64
printf %s 'hello' | base64 -w0                # encode without line wraps
printf %s 'NBSWY3DP' | base32 -d              # base32
printf %s 'aGVsbG8' | basenc --base64url -d   # base64url; may need '=' padding added
printf %s '68656c6c6f' | xxd -r -p            # hex to bytes
xxd -p -c0 file.bin                           # bytes to one hex line
iconv -f UTF-16LE -t UTF-8 in.txt             # UTF-16LE text
```

## Python

```python
import base64, binascii, codecs, urllib.parse

base64.b64decode(s)                            # strict base64
base64.b64decode(s + "=" * (-len(s) % 4))      # tolerate missing padding
base64.urlsafe_b64decode(s + "=" * (-len(s) % 4))
base64.b32decode(s); base64.b85decode(s); base64.a85decode(s)
bytes.fromhex(s.replace(" ", "").replace("\\x", ""))
binascii.hexlify(b, " ")                        # spaced hex
urllib.parse.unquote_to_bytes(s)               # URL decoding to bytes; keeps "+" and binary
urllib.parse.unquote_plus(s)                   # form data only: "+" as space, UTF-8 text
codecs.decode(s, "rot13")
codecs.decode(s, "unicode_escape")             # \u0041 and \x41 escapes
data.decode("utf-16-le")                       # PowerShell -EncodedCommand
int(s, 2).to_bytes((len(s) + 7) // 8, "big")  # binary string to bytes
```

## Common recipes

PowerShell `-EncodedCommand` is base64 over UTF-16LE:

```bash
printf %s "$B64" | base64 -d | iconv -f UTF-16LE -t UTF-8
```

A JWT is three base64url segments. Decode the header and payload; the signature is binary:

```python
import base64, json
header, payload, _ = token.split(".")
pad = lambda s: s + "=" * (-len(s) % 4)
print(json.loads(base64.urlsafe_b64decode(pad(header))))
print(json.loads(base64.urlsafe_b64decode(pad(payload))))
```

Decoding a JWT does not verify it. Say so when you report its claims.

Defanged indicators such as `hxxp://evil[.]com` or `1.2.3[.]4` are for reports only. Refang them
with `re.sub(r"\[\.\]", ".", s)` when matching, and keep them defanged in output.

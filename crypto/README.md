# crypto — Cryptography Library for EZ

> **Version:** 1.1.0  
> **Import:** `use "crypto"`  
> **Platform:** Windows (Advapi32 CryptoAPI + bcrypt CNG)  
> **Entry file:** `main.ez`

---

## Overview

`crypto` provides the cryptographic primitives an EZ program normally needs:

| Model | Purpose |
| --- | --- |
| `CryptoError` | Exception thrown by every failure the library can name |
| `SecureRandom` | OS-backed random bytes, tokens, unbiased picks, UUID v4 |
| `Hash` | SHA-1, SHA-256, SHA-384, SHA-512, MD5 |
| `HMAC` | HMAC with any of those hashes, plus constant-time `verify()` |
| `HKDF` | RFC 5869 key derivation (`extract`, `expand`, `derive`) |
| `PBKDF2` | Password key derivation (native `bcrypt.dll`, pure-EZ SHA-256 fallback) |
| `AESGCM` | Authenticated encryption, AES-128/192/256-GCM (CNG) |
| `AES` | AES-128/192/256-CBC (CryptoAPI; no integrity check) |
| `Base64` | Standard and URL-safe Base64, strict decoding |
| `Hex` | Lowercase hex encoding/decoding |
| `ConstantTime` | Timing-safe equality for tags, tokens and digests |
| `Crypto` | One-call facade: `encrypt(password, text)`, `decrypt(...)`, and helpers |
| `RC4` | **Deprecated.** Kept only for reading old data |

### Requirements

- **Windows.** Hashing, HMAC, AES-CBC and PBKDF2 use `Advapi32.dll`; `SecureRandom`
  and AES-GCM use `bcrypt.dll`. Both ship with Windows, but the library is not
  portable to Linux/macOS as it stands.
- An EZ interpreter whose `len()`/`substr()` are character-based and that
  provides `buffer()`/`buf_size()` (EZ 5.5+).

### Strings and bytes

EZ strings are UTF-8 text; byte arrays are arrays of integers `0–255`.

- A **string** argument is read as its stored UTF-8 bytes. `Hash.sha256("café")`
  hashes the 5 UTF-8 bytes of `café`, and `Base64.encode("café")` encodes them.
- A string built from raw bytes with `bytesToString()` / `buf_to_str()` keeps
  those exact bytes, including sequences that are not valid UTF-8, so
  `Base64.encode(bytesToString(binary))` and `Hash.sha256(binary)` still see
  the original bytes. **Do not run string operations** (`substr`, `upper`,
  concatenation, …) on binary data; they interpret it as text.
- **Byte arrays** are the safest way to carry binary data — keys, digests,
  ciphertext, decoded Base64, file contents. Every API that accepts binary
  also accepts a byte array, and `decodeToBytes()`, `hashBytes()`, `sealBytes()`
  and friends return byte arrays.

### Errors

Failures throw `CryptoError` (which extends `Exception`), so they can be
distinguished from programmer errors:

```ez
use "crypto"

try {
    Base64.decodeToBytes("not base64!")
}
catch (CryptoError e) {
    out "rejected: " + e.message
}
catch (e) {
    out "something else: " + str(e)
}
```

---

## Quick Start

```ez
use "crypto"

# Hashing
out Hash.sha256("abc")
# → "ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad"

# Random token for a session id or API key (256 bits, URL-safe)
token = SecureRandom.token()          # 43 characters, e.g. "kQ0f..."

# Symmetric encryption with a fresh key
key = AESGCM.generateKey()            # 32 random bytes
sealed = AESGCM.seal(key, "attack at dawn — 日本")
out AESGCM.unseal(key, sealed)        # → "attack at dawn — 日本"

# Protect a string with a password (one printable token)
blob = Crypto.encrypt("correct horse", "my secret")
out Crypto.decrypt("correct horse", blob)   # → "my secret"

# Sign and verify a webhook payload
sig = HMAC.sha256("webhook-secret", body)
ok = HMAC.verify("webhook-secret", body, sig)   # constant-time
```

---

## Model: `SecureRandom`

All randomness comes from `BCryptGenRandom` (`BCRYPT_USE_SYS_RNG`), not the C
library's `rand()`.

### `SecureRandom.bytes(n)` → `array`

`n` cryptographically secure random bytes as an array of integers `0–255`.
`n` must be an integer `>= 0`; `bytes(0)` returns `[]`.

```ez
key = SecureRandom.bytes(32)
```

### `SecureRandom.hex(n)` → `string`

`n` random bytes as `2n` lowercase hex characters.

```ez
out len(SecureRandom.hex(16))   # 32
```

### `SecureRandom.base64(n)` → `string`

`n` random bytes as standard padded Base64 (`4 * ceil(n / 3)` characters).

```ez
out len(SecureRandom.base64(12))   # 16
```

### `SecureRandom.token(n = 32)` → `string`

`n` random bytes as URL-safe Base64 with no padding. `token()` gives 43
characters (256 bits) suitable for session ids, API keys and reset links.

```ez
sessionId = SecureRandom.token()
```

### `SecureRandom.string(length, alphabet)` → `string`

`length` characters drawn uniformly from `alphabet` (no modulo bias). Throws
`CryptoError` if `alphabet` is empty.

```ez
pin = SecureRandom.string(8, "0123456789")
```

### `SecureRandom.alphanumeric(length)` → `string`

`length` random characters from `A-Z`, `a-z`, `0-9`.

### `SecureRandom.pick(items)` → element

Uniformly picks one element of a non-empty array. Throws `CryptoError` on an
empty array.

### `SecureRandom.shuffle(items)` → `array`

Returns a shuffled **copy** of `items` (Fisher–Yates); the original array is
untouched.

### `SecureRandom.randInt(minV, maxV)` → `integer`

Uniform integer in `[minV, maxV]`, inclusive at both ends. Uses rejection
sampling so every value has the same probability.

### `SecureRandom.randFloat()` → `number`

Uniform float in `[0.0, 1.0)` (never exactly `1.0`).

### `SecureRandom.uuid4()` → `string`

Random UUID version 4 (RFC 4122), e.g. `"3f2c…-…-4…-a…-…"`.

---

## Model: `Hash`

Hash a string (as its UTF-8 bytes) or a byte array. Each function has a hex
variant returning lowercase hex and a `*Bytes` variant returning a byte array.

| Hex (string) | Raw (byte array) | Output size | Algorithm |
| --- | --- | --- | --- |
| `Hash.sha256(data)` | `Hash.sha256Bytes(data)` | 32 bytes / 64 hex | SHA-256 |
| `Hash.sha384(data)` | `Hash.sha384Bytes(data)` | 48 bytes / 96 hex | SHA-384 |
| `Hash.sha512(data)` | `Hash.sha512Bytes(data)` | 64 bytes / 128 hex | SHA-512 |
| `Hash.sha1(data)` | `Hash.sha1Bytes(data)` | 20 bytes / 40 hex | SHA-1 |
| `Hash.md5(data)` | `Hash.md5Bytes(data)` | 16 bytes / 32 hex | MD5 |

```ez
out Hash.sha256("café")
# UTF-8 bytes 63 61 66 C3 A9 — matches sha256sum
out Hash.sha256Bytes("abc")[0]   # 186 (0xba)
```

> MD5 and SHA-1 are provided for compatibility (checksums, legacy protocols),
> not for new security designs. Use SHA-256 or better, and prefer `AESGCM` over
> homemade schemes.

---

## Model: `HMAC`

HMAC (RFC 2104) over the same hashes. `key` and `message` may each be a string
(UTF-8 bytes) or a byte array; all intermediate values stay in byte arrays.

| Method | Returns |
| --- | --- |
| `HMAC.sha256(key, message)` | lowercase hex (64 chars) |
| `HMAC.sha384(key, message)` | lowercase hex (96 chars) |
| `HMAC.sha512(key, message)` | lowercase hex (128 chars) |
| `HMAC.sha1(key, message)` | lowercase hex (40 chars) |
| `HMAC.md5(key, message)` | lowercase hex (32 chars) |
| `HMAC.raw(key, msgBytes, algId, hashLen, blockLen)` | raw byte array |

```ez
signature = HMAC.sha256("key", "msg")
# → "2d93cbc1be167bcb1637a4a23cbff01a7878f0c50ee833954ea5221bb1b8c628"
```

### `HMAC.verify(key, message, expectedHex, algorithm = "sha256")` → `bool`

Recomputes the HMAC and compares it to `expectedHex` in **constant time**
(`ConstantTime.equals`). `expectedHex` is trimmed and compared
case-insensitively; `algorithm` may be `"sha256"`, `"sha384"`, `"sha512"`,
`"sha1"` or `"md5"`. Throws `CryptoError` for any other algorithm.

Use this instead of `==` to check webhook signatures or signed cookies:

```ez
when HMAC.verify(secret, body, header["X-Signature"], "sha512") == false {
    throw Exception("bad signature")
}
```

---

## Model: `HKDF` (RFC 5869)

HKDF turns an already-strong secret (a key-exchange result, a master key) into
independent keys for different purposes. PBKDF2 is for low-entropy passwords;
HKDF is for high-entropy secrets.

Supported hashes: `"sha1"`, `"sha256"` (default), `"sha384"`, `"sha512"`.

### `HKDF.extract(salt, ikm, hash = "sha256")` → `array`

Returns the pseudorandom key (PRK) as bytes. `salt` may be `nil` or `""`
(treated as `hashLen` zero bytes). `ikm` and `salt` may be strings or byte
arrays.

### `HKDF.expand(prk, info, length, hash = "sha256")` → `array`

Expands `prk` to `length` bytes, bound to `info` (optional context string,
nullable). `length` must be `1 .. 255 * hashLen` or `CryptoError` is thrown.

### `HKDF.derive(ikm, salt, info, length, hash = "sha256")` → `array`

`extract` followed by `expand`; returns `length` key bytes.

### `HKDF.deriveHex(ikm, salt, info, length, hash = "sha256")` → `string`

Same as `derive`, as lowercase hex.

```ez
encKey = HKDF.derive(masterSecret, salt, "session-encryption", 32)
macKey = HKDF.derive(masterSecret, salt, "session-mac", 32)
```

RFC 5869 test case 1 (`ikm = 22 × 0x0b`, `salt = 00..0c`, `info = f0..f9`):

```ez
HKDF.deriveHex(ikm, salt, info, 42)
# → "3cb25f25faacd57a90434f64d0362f2a2d2d0a90cf1a5a4c5db02d56ecc4c5bf34007208d5b887185865"
```

---

## Model: `PBKDF2`

Password-based key derivation (RFC 2898). Uses Windows `bcrypt.dll`
(`BCryptDeriveKeyPBKDF2`), with a pure-EZ HMAC-SHA256 fallback when native
support is unavailable.

### `PBKDF2.deriveBytes(password, salt, iterations, keyLen, hash = "sha256")` → `array`

Derives `keyLen` raw bytes. `password` and `salt` may be strings (UTF-8) or
byte arrays. `hash` is `"sha1"`, `"sha256"` (default), `"sha384"` or
`"sha512"`. `iterations` and `keyLen` must be integers `>= 1`.

```ez
key = PBKDF2.deriveBytes("password", "salt", 100000, 32)
```

### `PBKDF2.derive(password, salt, iterations, keyLen)` → `string`

Legacy helper returning a lowercase hex string (SHA-256). Uses the pure-EZ
path; for new code prefer `deriveBytes()` with `>= 100000` iterations.

```ez
out PBKDF2.derive("password", "salt", 100000, 32)   # 64 hex chars
```

> For storing passwords, a memory-hard KDF (Argon2/bcrypt/scrypt) is stronger
> than PBKDF2; when PBKDF2 is required, use a random per-user salt, a high
> iteration count (≥ 100 000 for SHA-256), and compare derived keys with
> `ConstantTime.equals()` or `HMAC.verify()`.

---

## Model: `AESGCM` — authenticated encryption (recommended)

AES-GCM (AES-128/192/256) via Windows CNG. It encrypts **and** authenticates:
decryption fails with `CryptoError` if the ciphertext, nonce, associated data
or key is wrong. Use this for all new symmetric encryption.

- `key`: byte array of 16, 24 or 32 bytes (a string is taken as its bytes).
- `nonce`: **12 bytes**, fresh for every message under the same key
  (`AESGCM.generateNonce()`).
- `aad` (optional): associated data that is authenticated but not encrypted
  (a header, user id, …). It must be supplied again, identically, to decrypt.
- `plaintext` / `ciphertext` may be strings (UTF-8) or byte arrays.

### Key and nonce helpers

```ez
key   = AESGCM.generateKey()      # 32 random bytes (256 bits); or 128/192
nonce = AESGCM.generateNonce()    # 12 random bytes
```

`generateKey(bits = 256)` accepts `128`, `192` or `256`; anything else throws
`CryptoError`.

### Low-level: `encrypt` / `decrypt`

```ez
static task encrypt(key, nonce, plaintext, aad = nil)
#   → { "ciphertext": bytes, "tag": bytes }

static task decrypt(key, nonce, ciphertext, tag, aad = nil)     # → bytes
static task decryptText(key, nonce, ciphertext, tag, aad = nil) # → string (UTF-8)
```

```ez
key = AESGCM.generateKey()
nonce = AESGCM.generateNonce()
result = AESGCM.encrypt(key, nonce, "café 日本 👍", "header")
out AESGCM.decryptText(key, nonce, result["ciphertext"], result["tag"], "header")
```

### Packed: `seal` / `unseal` (random nonce included)

`seal` generates a fresh 12-byte nonce and packs **nonce ‖ ciphertext ‖ tag**
(minimum 28 bytes) into one Base64 string; `sealBytes` returns the packed
bytes instead. `unseal` / `unsealBytes` verify and decrypt, returning a string
or byte array respectively.

```ez
static task seal(key, plaintext, aad = nil)          # → Base64 string
static task sealBytes(key, plaintext, aad = nil)     # → byte array
static task unseal(key, sealed, aad = nil)           # → string
static task unsealBytes(key, packed, aad = nil)      # → byte array
```

```ez
key = AESGCM.generateKey()
sealed = AESGCM.seal(key, "attack at dawn — 日本")
out AESGCM.unseal(key, sealed)                       # → "attack at dawn — 日本"

# Binary data
packed = AESGCM.sealBytes(key, [0, 1, 255])
out AESGCM.unsealBytes(key, packed)                  # → [0, 1, 255]
```

Sealing the same text twice gives different output each time (fresh nonce).
A wrong key, altered ciphertext/tag, or different associated data throws
`CryptoError`.

---

## Model: `AES` — AES-CBC (legacy, unauthenticated)

AES-128/192/256 in CBC mode with PKCS#7 padding via CryptoAPI. **CBC does not
authenticate**: tampering is not reliably detected. Prefer `AESGCM` or
`Crypto.encrypt()` for new data; `AES` remains for existing CBC data.

- `key`: 16, 24 or 32 bytes (string or byte array).
- `iv`: 16 bytes; use a fresh `AES.generateIv()` for every message.
- Do not reuse an IV under the same key.

```ez
AES.generateKey(bits = 256)         # → byte array (16/24/32 bytes)
AES.generateIv()                    # → 16 random bytes

AES.encrypt(key, iv, plaintext)     # → Base64 ciphertext
AES.decrypt(key, iv, cipherBase64)  # → string (UTF-8)

AES.encryptBytes(key, iv, data)     # → byte array ciphertext
AES.decryptBytes(key, iv, data)     # → byte array plaintext
```

```ez
key = AES.generateKey()
iv = AES.generateIv()
b64 = AES.encrypt(key, iv, "café 日本")
out AES.decrypt(key, iv, b64)       # → "café 日本"
```

---

## Model: `Base64`

Standard RFC 4648 alphabet (`+`, `/`, padded with `=`) and URL-safe alphabet
(`-`, `_`, no padding). Input may be a string (UTF-8 bytes) or a byte array.

| Method | Returns | Notes |
| --- | --- | --- |
| `Base64.encode(input)` | `string` | Standard alphabet, padded |
| `Base64.encodeUrl(input)` | `string` | URL-safe alphabet, no padding |
| `Base64.decodeToBytes(encoded)` | `array` | Accepts either alphabet, optional padding, ignores ASCII whitespace |
| `Base64.decode(encoded)` | `string` | `decodeToBytes` read as UTF-8 text |
| `Base64.decodeUrl(encoded)` | `string` | Same as `decode` |

Decoding is **strict**: an invalid character, a length of `4k+1`, or data after
`=` throws `CryptoError`.

```ez
out Base64.encode("Hello")          # → "SGVsbG8="
out Base64.encode([72, 101, 108, 108, 111])  # → "SGVsbG8="
out Base64.encode("café 日本 👍")   # → "Y2Fmw6kg5pel5pysIPCfkY0="
out Base64.encodeUrl("a")           # → "YQ"
out Base64.decode("SGVsbG8=")       # → "Hello"
out Base64.decodeToBytes("AP8=")    # → [0, 255]
```

All 256 byte values round-trip through `encode`/`encodeUrl` and
`decodeToBytes`:

```ez
bytes = [0, 127, 128, 255]
out Base64.decodeToBytes(Base64.encode(bytes))   # → [0, 127, 128, 255]
```

For binary data always use `decodeToBytes()`; `decode()` interprets the bytes
as UTF-8 text.

---

## Model: `Hex`

Lowercase hexadecimal. Input may be a string (UTF-8 bytes) or byte array.

| Method | Returns | Notes |
| --- | --- | --- |
| `Hex.encode(input)` | `string` | Lowercase hex, 2 characters per byte |
| `Hex.decode(hex)` | `array` | Accepts upper/lower case; throws on odd length or non-hex |
| `Hex.decodeText(hex)` | `string` | `decode` read as UTF-8 text |

```ez
out Hex.encode("abc")            # → "616263"
out Hex.encode([0, 255, 16])     # → "00ff10"
out Hex.decode("00FfA0")         # → [0, 255, 160]
out Hex.decodeText("636166c3a9") # → "café"
```

---

## Model: `ConstantTime`

### `ConstantTime.equals(a, b)` → `bool`

Compares two strings (UTF-8) or byte arrays without stopping at the first
differing byte. Use it for MACs, tokens, digests and derived keys instead of
`==`. (Interpreted-language best effort: the loop always covers the longer
input, though a length difference itself is observable.)

```ez
out ConstantTime.equals("secret", "secret")       # → true
out ConstantTime.equals("abc", [97, 98, 99])      # → true
```

---

## Model: `Crypto` — facade

Convenience wrappers over the models above.

### Password-based encryption: `Crypto.encrypt` / `Crypto.decrypt`

```ez
static task encrypt(password, plaintext, iterations = 210000)  # → string
static task decrypt(password, token)                           # → string
```

Derives a 256-bit key with PBKDF2-HMAC-SHA256 (fresh 16-byte random salt),
then encrypts with AES-256-GCM under a fresh 12-byte nonce. The header
(format, iteration count, salt) is authenticated as AES-GCM associated data.

Token format:

```
ezc1$<iterations>$<salt-urlbase64>$<nonce||ciphertext||tag-urlbase64>
```

- Output is a single printable line, different every time.
- `iterations` must be `1 .. 10 000 000` (default `210000`).
- A wrong password, tampered field, unknown format, missing password or
  out-of-range iteration count throws `CryptoError`.

```ez
token = Crypto.encrypt("correct horse", "my secret — ünïcode 👍")
out Crypto.decrypt("correct horse", token)
# → "my secret — ünïcode 👍"
```

> The token carries its iteration count; decryption caps it at 10 000 000 so a
> hostile token cannot make the process spin. Anyone holding the token can
> offline-attack the password, so use a strong password.

### Other facade methods

| Method | Same as |
| --- | --- |
| `Crypto.sha256(text)` | `Hash.sha256(text)` |
| `Crypto.sha1(text)` | `Hash.sha1(text)` |
| `Crypto.md5(text)` | `Hash.md5(text)` |
| `Crypto.hmac(key, message)` | `HMAC.sha256(key, message)` |
| `Crypto.aesEncrypt(key, iv, text)` | `AES.encrypt(key, iv, text)` |
| `Crypto.aesDecrypt(key, iv, b64)` | `AES.decrypt(key, iv, b64)` |
| `Crypto.uuid()` | `SecureRandom.uuid4()` |
| `Crypto.randomBytes(n)` | `SecureRandom.bytes(n)` |
| `Crypto.randomHex(n)` | `SecureRandom.hex(n)` |
| `Crypto.randomToken(n = 32)` | `SecureRandom.token(n)` |
| `Crypto.equals(a, b)` | `ConstantTime.equals(a, b)` |
| `Crypto.base64Encode(input)` | `Base64.encode(input)` |
| `Crypto.base64Decode(text)` | `Base64.decode(text)` |
| `Crypto.base64UrlEncode(input)` | `Base64.encodeUrl(input)` |
| `Crypto.base64UrlDecode(text)` | `Base64.decode(text)` |
| `Crypto.hexEncode(input)` | `Hex.encode(input)` |
| `Crypto.hexDecode(hex)` | `Hex.decode(hex)` |
| `Crypto.rc4Encrypt(key, text)` | Deprecated RC4 (prints a warning) |
| `Crypto.rc4Decrypt(key, b64)` | Deprecated RC4 (prints a warning) |

---

## Model: `RC4` (deprecated)

RC4 is broken and must not be used for new designs. It is retained only to
read or write data that already uses it. `Crypto.encrypt()` / `AESGCM` replace
it.

```ez
cipher = RC4("my-secret-key-123")   # key must be non-empty
cipher.processBytes(input)          # → byte array
```

`processBytes` accepts a string (UTF-8 bytes) or byte array and advances the
cipher's state. Never reuse one instance for a second message; create a fresh
`RC4(key)` to decrypt.

```ez
encBytes = RC4(key).processBytes(plain)
decBytes = RC4(key).processBytes(encBytes)
plainBack = bytesToString(decBytes)
```

---

## Full Example: Password Login

```ez
use "crypto"

# Registration: store salt and derived key (hex), never the password.
salt = bytesToString(SecureRandom.bytes(16))
storedKey = Hex.encode(PBKDF2.deriveBytes("hunter2", salt, 210000, 32))

# Login: derive again with the stored salt and compare in constant time.
task checkPassword(password, salt, storedKey) {
    candidate = Hex.encode(PBKDF2.deriveBytes(password, salt, 210000, 32))
    give ConstantTime.equals(candidate, storedKey)
}

out checkPassword("hunter2", salt, storedKey)   # → true
out checkPassword("hunter3", salt, storedKey)   # → false
```

## Full Example: Signed Webhook

```ez
use "crypto"

SECRET = SecureRandom.token()

task sign(body) {
    give HMAC.sha256(SECRET, body)
}

task verifyWebhook(body, receivedSignature) {
    give HMAC.verify(SECRET, body, receivedSignature)
}

body = "event=paid&amount=42"
sig = sign(body)
out verifyWebhook(body, sig)            # → true
out verifyWebhook(body + " ", sig)      # → false
```

## Full Example: Encrypt a File with a Password

```ez
use "crypto"

# High-level: Crypto.encrypt handles PBKDF2 + salt + nonce + AES-GCM.
sealed = Crypto.encrypt("file passphrase", contents)
writeFile("data.enc", sealed)

loaded = readFile("data.enc")
contents = Crypto.decrypt("file passphrase", loaded)
```

---

## Security Notes

- **Use `AESGCM` (or `Crypto.encrypt`) over `AES` (CBC).** CBC does not
  authenticate ciphertext; a wrong key may yield garbage rather than an error.
- **Never reuse a GCM nonce** under the same key. `seal()` and
  `Crypto.encrypt()` generate a fresh random nonce each call; if you call
  `AESGCM.encrypt()` directly, generate a new nonce (or use `generateNonce()`)
  for every message.
- **Compare secrets with `ConstantTime.equals` / `HMAC.verify`**, not `==`.
- **MD5 and SHA-1** are for compatibility only; use SHA-256+.
- **RC4 is deprecated.** It is provided only for compatibility.
- **Key derivation is only as strong as its inputs.** PBKDF2 with a random,
  per-secret salt and a high iteration count (≥ 100 000 for SHA-256) is the
  minimum for passwords; Argon2/bcrypt/scrypt are better where available.
- **Never disable verification.** `Crypto.decrypt`, `AESGCM.decrypt`,
  `AESGCM.unseal` and `HMAC.verify` all fail closed (throw or return false) on
  altered data.

---

## Compatibility with 1.0.x

- Existing calls for ASCII text and byte arrays keep the same results.
- Non-ASCII strings and binary strings are now hashed/encoded/encrypted by
  their stored bytes (UTF-8 for text; original bytes for
  `bytesToString()`-built strings) instead of truncating or re-encoding.
- `Base64.decodeToBytes()` now throws `CryptoError` on malformed input
  (invalid characters, impossible length, data after padding) instead of
  silently decoding wrong bytes. Whitespace (including line wrapping) and
  missing padding are still accepted.
- `AES.encrypt` / `AES.decrypt` now take keys as UTF-8 bytes and treat
  plaintext as UTF-8; keys and IVs are checked to be exactly 16/24/32 and 16
  bytes.
- PBKDF2.derive(password, salt, iterations, keyLen) keeps its old output
  format (lowercase hex, SHA-256).

---

## Tests

```bash
cd <ezlib>/crypto
ez test.ez
```

The suite checks published vectors (FIPS 180-4 SHA digests, RFC 4231 HMAC,
RFC 4648 Base64, RFC 5869 HKDF, NIST SP 800-38D AES-GCM, RFC 2898 PBKDF2) and
cross-checks AES/HMAC/PBKDF2 output against values produced independently with
Python. It currently reports **208 passed, 0 failed**.

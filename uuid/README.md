# UUID for EZ (v4 & v7)

Production-ready, RFC-compliant Universally Unique Identifier (UUID) library for the EZ programming language.

Supports:
- **UUID Version 4** (RFC 4122) — Cryptographically secure random UUIDs
- **UUID Version 7** (RFC 9562) — Time-ordered, millisecond-precision, sortable UUIDs with sub-millisecond monotonicity
- Canonical 8-4-4-4-12 hex formatting, validation, parsing, byte array conversions, raw 32-char hex, Nil (`00000000-...`), and Max (`ffffffff-...`) constants
- Object-oriented `UUID` model or functional helpers (`uuidv4()`, `uuidv7()`)

---

## Installation

Using the EZ package manager:

```bash
ez install uuid
```

Or copy the `uuid` package directory to your EZ libraries directory (`C:/ezlib/uuid` or local project).

---

## Quick Start

```ez
use "uuid"

// Generate a random UUID v4
id4 = UUID.v4()
out id4  // e.g. "6113ee8a-ae98-4686-8b9c-2c5d784fa3ee"

// Generate a time-sortable UUID v7
id7 = UUID.v7()
out id7  // e.g. "01a202c7-6535-703b-a412-81756ff3c925"

// Extract timestamp from UUID v7
ts = UUID.getTimestamp(id7)
out ts   // 1795342951733 (epoch milliseconds)

dt = UUID.getDate(id7)
out dt.format("%Y-%m-%d %H:%M:%S")
```

---

## UUID v4 vs UUID v7: Which Should You Use?

| Feature | UUID v4 (RFC 4122) | UUID v7 (RFC 9562) |
|---|---|---|
| **Entropy Source** | 122 bits random data | 48-bit timestamp + 12-bit sequence/rand + 62-bit random |
| **Sortability** | Unsorted / Random | **Natural chronological order** (monotonic) |
| **Database Performance** | Causes B-Tree index fragmentation | **Cache-friendly & append-optimized for B-Trees / LSM** |
| **Primary Use Cases** | Session tokens, opaque identifiers, nonces | **Database primary keys, distributed events, audit logs** |

---

## API Reference

### 1. Static Generation Methods

#### `UUID.v4() -> string`
Generates a random RFC 4122 Version 4 UUID in canonical `8-4-4-4-12` format.

```ez
id = UUID.v4()
```

#### `UUID.v7(customTimestamp = nil) -> string`
Generates an RFC 9562 Version 7 UUID.
- If `customTimestamp` is omitted or `nil`, uses current epoch time in milliseconds with automatic sub-millisecond sequence counter to guarantee strict monotonic sorting.
- If `customTimestamp` is provided (integer ms), embeds that specific timestamp.

```ez
// Current time
id = UUID.v7()

// Specific epoch timestamp
idPast = UUID.v7(1700000000000)
```

#### `UUID.nilUuid() -> string` / `UUID.NIL`
Returns `00000000-0000-0000-0000-000000000000`.

#### `UUID.maxUuid() -> string` / `UUID.MAX`
Returns `ffffffff-ffff-ffff-ffff-ffffffffffff`.

---

### 2. Validation & Inspection

#### `UUID.isValid(str) -> bool` / `UUID.validate(str) -> bool`
Validates that a string is in canonical 8-4-4-4-12 hex format (also tolerates surrounding `{...}` or `urn:uuid:` prefixes).

```ez
UUID.isValid("f47ac10b-58cc-4372-a567-0e02b2c3d479") // true
UUID.isValid("invalid")                                // false
```

#### `UUID.validateV4(str) -> bool`
Returns `true` only if the string is valid and has version `4`.

#### `UUID.validateV7(str) -> bool`
Returns `true` only if the string is valid and has version `7`.

#### `UUID.version(uuidStrOrBytes) -> integer|nil`
Returns the version number (e.g., `4` or `7`).

#### `UUID.variant(uuidStrOrBytes) -> string|nil`
Returns the variant name: `"RFC4122"`, `"NCS"`, `"Microsoft"`, or `"Future"`.

#### `UUID.getTimestamp(uuidStrOrBytes) -> integer|nil`
Extracts the 48-bit Unix timestamp in milliseconds from a UUID v7 (or `nil` if not v7).

#### `UUID.getDate(uuidStrOrBytes) -> DateTime|nil`
Returns an EZ `DateTime` object corresponding to the UUID v7 timestamp.

---

### 3. Parsing and Conversions

#### `UUID.parse(str) -> array`
Converts a canonical UUID string to a 16-byte integer array (`[0..255]`). Throws an error on invalid strings.

```ez
bytes = UUID.parse("f47ac10b-58cc-4372-a567-0e02b2c3d479")
// len(bytes) == 16
```

#### `UUID.stringify(bytes) -> string`
Converts a 16-byte integer array back into a canonical UUID string.

```ez
strVal = UUID.stringify(bytes)
```

#### `UUID.toHex(str) -> string`
Strips hyphens and returns the 32-character lowercase hex string.

#### `UUID.fromHex(hex32) -> string`
Converts a 32-character hex string into a dashed canonical UUID string.

#### `UUID.compare(a, b) -> integer`
Compares two UUIDs lexicographically: returns `-1` if `a < b`, `0` if equal, `1` if `a > b`.

#### `UUID.equal(a, b) -> bool`
Case-insensitive equality comparison.

---

### 4. Object-Oriented `UUID` Model

You can also instantiate `UUID` instances:

```ez
// Generate fresh v4
u = UUID()

// Or wrap existing string / 16-byte array
u = UUID("01a202c7-6535-703b-a412-81756ff3c925")

out u.toString()       // "01a202c7-6535-703b-a412-81756ff3c925"
out u.toBytes()        // [1, 162, 2, 199, ...] (16 bytes)
out u.toHex()          // "01a202c76535703ba41281756ff3c925"
out u.getVersion()     // 7
out u.getVariant()     // "RFC4122"
out u.getTimestamp()   // 1795342951733
out u.getDate().format("%Y-%m-%d") // "2026-11-22"

out u.equals("01a202c7-6535-703b-a412-81756ff3c925") // true
```

---

### 5. Standalone Top-Level Functions

For convenience:

```ez
id4 = uuidv4()
id7 = uuidv7()
id  = uuid()           // alias for uuidv4()

isValid = uuidValidate(strVal)
bytes   = uuidParse(strVal)
strVal  = uuidStringify(bytes)
ts      = uuidTimestamp(id7)
ver     = uuidVersion(id)
```

---

## Running Tests

From the package directory:

```bash
ez.exe test_uuid.ez
```

---

## License

MIT License.

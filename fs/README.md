# fs

Native file system access for EZ, via Kernel32 FFI — no C++
`std::filesystem` dependency.

```ez
use "fs"

mkdir("C:\\temp\\new_folder")
exists("C:\\temp\\new_folder")      # -> true
isDir("C:\\temp\\new_folder")       # -> true

writeFile("C:\\temp\\new_folder\\hello.txt", "hi")   # builtin, not from fs
readFile("C:\\temp\\new_folder\\hello.txt")           # builtin, not from fs
```

Windows only — goes through `Kernel32.dll`. Throws at load time if the DLL,
or any of the functions this library needs from it, can't be found.

## `readFile` / `writeFile` / `appendFile`

These are **not** part of this library — they're EZ builtins, already
global, and `fs` never re-exports them. Use them directly:

```ez
content = readFile(path)
writeFile(path, content)
appendFile(path, content)
```

## Checking a path

```ez
exists("C:\\temp\\file.txt")     # -> true / false
isDir("C:\\temp")                # -> true / false, false if it doesn't exist
isFile("C:\\temp\\file.txt")     # -> true / false, false if it doesn't exist
```

## Listing a directory

```ez
listDir("C:\\temp")              # every entry, "." and ".." excluded
listDir("C:\\temp", "*.txt")     # only entries matching a glob pattern
```

Returns an array of names (not full paths) directly inside `path`. Not
recursive — combine with `join(...)` to build full paths for anything you
want to descend into, or use `copyAll`/`removeAll` below if a whole-tree
operation is what you actually want.

## Creating directories

```ez
mkdir("C:\\temp\\new_folder")           # fails if the parent doesn't exist
mkdirAll("C:\\temp\\a\\b\\c")           # creates every missing parent too
```

Both return `true` on success. `mkdirAll` also returns `true` if the path
already exists and is a directory.

## Copying

```ez
copy("a.txt", "b.txt")                  # single file, overwrites b.txt if present
copyAll("srcDir", "destDir")            # recursive; copy() if src is a file
```

`copyAll` creates `destDir` (and any missing parents) if it doesn't exist,
then recursively copies every file and subdirectory. Returns `true` only
if everything copied successfully.

## Moving / renaming

```ez
move("a.txt", "b.txt")                  # overwrites b.txt if present (default)
move("a.txt", "b.txt", false)           # fails instead, if b.txt exists
```

`overwrite` defaults to `true`, matching `copy()`'s behavior — the
underlying Win32 calls don't agree by default (plain move fails on an
existing destination, plain copy doesn't), so this library picks one
consistent default across both rather than leaving that asymmetry for you
to trip over.

## Deleting

```ez
remove("C:\\temp\\file.txt")            # file, or an *empty* directory
removeAll("C:\\temp\\someDir")          # recursive; same as remove() for a file
```

`remove()` on a missing path returns `false` (there was nothing to
remove). `removeAll()` on a missing path returns `true` (nothing left to
remove counts as done) — this matches the rest of the library's
"not-found isn't a failure to get rid of it" convention for the recursive
variant specifically.

`remove` is also EZ's builtin for dropping an array element — `use "fs"`
doesn't break that; `remove(path)` and `remove(array, index)` are both
handled by the same exported function based on what you pass it:

```ez
remove(myArray, 2)     # drops index 2 from myArray, same as the builtin
```

## File info

```ez
size("C:\\temp\\file.txt")              # bytes, or -1 if it doesn't exist
modifiedTime("C:\\temp\\file.txt")      # ms since Unix epoch, or -1
```

`modifiedTime()` comes with one honest caveat — see
[Before trusting modifiedTime()](#before-trusting-modifiedtime) below.

## Path helpers

Pure string manipulation — none of these touch the filesystem or require
the path to exist.

```ez
join("C:\\temp", "file.txt")            # -> "C:\temp\file.txt"
joinAll(["C:\\temp", "a", "b.txt"])     # -> "C:\temp\a\b.txt"

dirname("C:\\temp\\file.txt")           # -> "C:\temp"
basename("C:\\temp\\file.txt")          # -> "file.txt"
extname("C:\\temp\\file.txt")           # -> ".txt"

absolutePath("..\\file.txt")            # resolves "." / ".." the way Windows would
```

`dirname`/`basename` accept either `\` or `/` as a separator. `absolutePath`
doesn't require the path to exist — it just resolves what Windows would
consider the full path — and returns `nil` if Windows can't parse it at
all.

## Before trusting `modifiedTime()`

```ez
_hasFloat64PrecisionLimit()     # -> true or false
```

`modifiedTime()`'s underlying arithmetic (100-nanosecond ticks since 1601)
produces numbers large enough that, for any modern date, they may already
exceed what a IEEE-754 double can represent exactly. Whether that's
actually happening depends on how EZ's number type is implemented, which
this library has no way to know for certain. Run
`_hasFloat64PrecisionLimit()` once on your machine:

- **`false`** — EZ has wider integer support, `modifiedTime()` is fine.
- **`true`** — integers above 2^53 are being silently rounded, and
  `modifiedTime()` results may be off by anywhere from milliseconds to
  whole seconds, on every call, not just as an edge case.

This library deliberately doesn't try to work around that arithmetic
blindly — a fix written without knowing whether the precision loss is
real would just be a different, unverified guess. `size()` isn't affected
by this in practice (file sizes would need to reach multiple petabytes
before the same ceiling matters).

## Errors

```ez
lastError()          # description of the last failing mkdir/copy/move/remove
lastErrorCode()       # the raw Windows GetLastError() code for it
```

Set by `mkdir`, `copy`, `move`, `remove`, `copyAll` (via the `copy`/`mkdirAll`
calls it makes), and `absolutePath`. Not translated to human-readable text
via `FormatMessageA` — just a plain description of which operation failed,
plus the raw code if you want to look it up yourself.

## License

MIT
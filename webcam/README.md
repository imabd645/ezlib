# EZ Webcam

Live webcam preview, snapshots (disk + in-memory), and AVI recording for EZ, built on Video for Windows (`avicap32.dll`).

> **Platform:** Windows only (Win32 FFI via `User32.dll`, `Kernel32.dll`, `avicap32.dll`).

## Install

```
import "ezwebcam"
```

## Quick Start

```ez
import "ezwebcam"

cam = new WebcamSession()

ok = cam.open("My Camera", 640, 480, 0)
when ok == false {
    print(cam.lastErrorText())
}

while cam.update() {
    // keep this loop running to pump window messages / render the preview
}

cam.close()
```

## Concept: Sessions

Every camera is a `WebcamSession`. Create one instance per physical camera you want to use — nothing is shared globally, so you can run multiple cameras at once:

```ez
front = new WebcamSession()
back = new WebcamSession()

front.open("Front Cam", 640, 480, 0)
back.open("Back Cam", 640, 480, 1)
```

## API Reference

### `listDrivers()`

Module-level task. Lists up to 10 connected video capture drivers, in order.

```ez
drivers = listDrivers()
i = 0
while i < len(drivers) {
    print(drivers[i])
    i = i + 1
}
```

Returns: `array of string` — driver names. The index of a name in this list is the `driverIndex` you pass to `open()`. Returns an empty array if the underlying driver-enumeration function couldn't be resolved.

---

### `WebcamSession`

#### `session.open(title, width, height, driverIndex)`

Opens a preview window and connects to a capture driver. Must succeed before any other method is used.

| Param | Type | Description |
|---|---|---|
| `title` | string | Window title |
| `width` | int | Preview width in pixels |
| `height` | int | Preview height in pixels |
| `driverIndex` | int | `0` for the first/default webcam, `1` for the second, etc. Use `listDrivers()` to find valid indices. |

Returns: `bool` — `true` on success, `false` on failure (check `lastErrorText()` for why).

```ez
cam = new WebcamSession()
ok = cam.open("Preview", 640, 480, 0)
```

---

#### `session.update()`

Pumps the window's message queue. Call this continuously in a loop while the camera is open — it's what keeps the preview rendering and the window responsive.

Returns: `bool` — `true` while the window is still open, `false` once it has been closed (e.g. by the user).

```ez
while cam.update() {
    // your per-frame logic here
}
```

---

#### `session.capture(filepath)`

Saves the current frame to disk as a DIB (`.bmp`-compatible) file.

| Param | Type | Description |
|---|---|---|
| `filepath` | string | Destination path |

Returns: `bool` — `true` if the save was issued (the driver must already be connected via a successful `open()`), `false` otherwise.

```ez
cam.capture("snapshot.bmp")
```

---

#### `session.captureToMemory()`

Grabs the current frame into memory instead of a file, via the clipboard.

Returns: `array` — `[buffer, byteSize]` on success, or an empty array `[]` on failure.

```ez
result = cam.captureToMemory()
when len(result) == 2 {
    buf = result[0]
    size = result[1]
    // do something with the raw DIB bytes in buf
}
```

---

#### `session.startRecording(filepath)`

Starts recording an AVI file. **This call blocks** until `stopRecording()` is called from elsewhere — it runs AVICap's own internal capture loop. Call it from a separate task/thread (see `spawn()` / `Channel` in `BUILTINS.md`) so your main `update()` loop isn't frozen.

| Param | Type | Description |
|---|---|---|
| `filepath` | string | Destination `.avi` path |

Returns: `bool` — `true` if recording completed successfully, `false` if it failed or was aborted.

```ez
spawn(task() {
    cam.startRecording("out.avi")
})
```

---

#### `session.stopRecording()`

Stops an in-progress recording. Call this from a different task/thread than the one running `startRecording()`.

Returns: `bool` — `true` if the stop message was sent.

```ez
cam.stopRecording()
```

---

#### `session.isRecording()`

Returns: `bool` — whether a recording is currently in progress.

---

#### `session.setErrorCallback(handler)`

Registers a callback invoked by AVICap on driver errors.

| Param | Type | Description |
|---|---|---|
| `handler` | function | `(hwnd, id, message) -> int` |

Returns: `bool` — `true` if registered (requires a successful `open()` first).

```ez
cam.setErrorCallback(task(hwnd, id, message) {
    print("Camera error: " + message)
    give 1
})
```

---

#### `session.setStatusCallback(handler)`

Registers a callback invoked by AVICap on status updates. Same signature and return convention as `setErrorCallback`.

```ez
cam.setStatusCallback(task(hwnd, id, message) {
    print("Camera status: " + message)
    give 1
})
```

---

#### `session.lastErrorText()`

Returns: `string` — the most recent error message recorded by this session (empty string if none).

```ez
print(cam.lastErrorText())
```

---

#### `session.close()`

Disconnects the driver, destroys the capture and parent windows, and frees any registered callbacks. Safe to call even if `open()` never succeeded.

```ez
cam.close()
```

## Full Example

```ez
import "ezwebcam"

drivers = listDrivers()
print("Found " + len(drivers) + " camera(s)")

cam = new WebcamSession()
ok = cam.open("Webcam", 640, 480, 0)
when ok == false {
    print("Failed to open: " + cam.lastErrorText())
}

cam.setErrorCallback(task(hwnd, id, message) {
    print("Error: " + message)
    give 1
})

frames = 0
while cam.update() {
    frames = frames + 1
    when frames == 100 {
        cam.capture("frame100.bmp")
    }
}

cam.close()
```

## Notes

- `open()` must succeed before calling any other session method — check its return value.
- `startRecording()` is blocking by design (a Video for Windows quirk); run it on its own task.
- Every session owns its own windows and callback pointers, so multiple `WebcamSession` instances can run concurrently against different cameras.
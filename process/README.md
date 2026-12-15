# process

Process management and Windows startup registration for EZ.

```ez
use "process"
```

**Version:** 0.1.0

## Quick Start

```ez
use "process"

# Run and capture output
res = await Process.run("echo hello")
out res["stdout"]
out "exit=" + str(res["exitCode"])

# Run in background
proc = await Process.start("ping -n 5 127.0.0.1")
out "pid=" + str(proc.pid)
code = await proc.wait(10000)
out proc.stdout()
await proc.close()

# Add a program to Windows startup
await Startup.add("My App", "C:/path/to/app.exe --minimized", {"scope": "user"})
```

## Options

Pass options as the last argument to `Process.run` / `Process.start`:

| Option | Default | Description |
| --- | --- | --- |
| `args` | none | Array of arguments for direct executable mode |
| `shell` | auto | `true` = run command through `cmd.exe`; `false` = executable + `args` |
| `cwd` | inherited | Working directory |
| `env` | inherited | Dictionary of environment variables to set |
| `input` | none | String written to process stdin |
| `timeoutMs` | `0` | `Process.run` timeout (`0` = wait forever) |
| `background` | `false` | `Process.run` returns a `Process` handle immediately instead of waiting |
| `window` | `"hidden"` | `"hidden"`, `"normal"`, `"new"`/`"console"`, or `"detached"` |
| `newProcessGroup` | `false` | Start in a new process group |

`shell` defaults to `true` when `args` is not provided, and to `false` when
`args` is an array.

## `Process`

### `Process.run(command, options = nil)` → `dict`
Runs a process and waits. Returns:

```ez
{
  "pid": 1234,
  "exitCode": 0,
  "stdout": "...",
  "stderr": "...",
  "ok": true,
  "timedOut": false,
  "durationMs": 45
}
```

```ez
res = await Process.run("dir")
out res["stdout"]
```

```ez
res = await Process.run("cmd.exe", {"args": ["/c", "echo direct mode"]})
```

```ez
res = await Process.run("ping -n 10 127.0.0.1", {"timeoutMs": 500})
out str(res["timedOut"])   # true
```

With `{"background": true}`, returns a `Process` instance instead of waiting.

### `Process.start(command, options = nil)` → `Process`
Starts a background process and returns immediately.

```ez
proc = await Process.start("notepad.exe")
out proc.pid
```

Aliases: `Process.spawn(...)`, `Process.background(...)`.

### `Process.startShell(command, options = nil)` / `Process.runShell(...)`
Force shell mode.

```ez
res = await Process.runShell("echo %PATH%")
proc = await Process.startShell("ping -n 30 127.0.0.1")
```

### Process handle methods

| Method | Description |
| --- | --- |
| `wait(timeoutMs = 0)` → `int` / `nil` | Wait for exit; returns exit code or `nil` on timeout |
| `isRunning()` → `bool` | Whether the process is still running |
| `status()` → `dict` | `{pid, running, exited, exitCode, timedOut}` |
| `kill()` → `bool` | Terminate process and its child tree |
| `stdout()` | Current captured stdout |
| `stderr()` | Current captured stderr |
| `result(timeoutMs = 0)` → `dict` | Wait then return result dictionary |
| `close(killFirst = false)` | Release handle; deletes temp files when exited |
| `detach()` | Release handle without killing; leaves output files |
| `cleanup()` → `bool` | Delete temp files once exited |

```ez
proc = await Process.start("ping -n 30 127.0.0.1")
await proc.wait(500)
status = await proc.status()
out status["running"]
await proc.kill()
await proc.close()
```

## `Startup`

Windows Registry `Run` key entries (`HKCU` for `"user"`, `HKLM` for `"machine"`).

| Method | Description |
| --- | --- |
| `Startup.add(name, command, options = nil)` → `true` | Register a startup command |
| `Startup.remove(name, options = nil)` → `bool` | Remove an entry |
| `Startup.get(name, options = nil)` → `string` | Get command or `""` |
| `Startup.exists(name, options = nil)` → `bool` | Check whether an entry exists |
| `Startup.list(options = nil)` → `dict` | `{name: command}` of all entries |
| `Startup.commandFor(executable, args = nil)` → `string` | Build a quoted startup command line |

Options: `scope` (`"user"` default, or `"machine"`), `subkey` (override registry subkey).

```ez
cmd = Startup.commandFor("C:/Program Files/My App/app.exe", ["--tray"])
await Startup.add("My App", cmd, {"scope": "user"})

entries = await Startup.list()
out entries["My App"]

await Startup.remove("My App")
```

## Top-level helpers

```ez
res = await runProcess("echo hi")
proc = await startProcess("ping -n 5 127.0.0.1")
await addToStartup("Name", "C:/path/app.exe")
await removeFromStartup("Name")
entries = await listStartup()
```

## Errors

```ez
try {
    await Process.run("C:/missing/tool.exe", {"shell": false})
} catch (ProcessError e) {
    out "process error: " + str(e)
}
```

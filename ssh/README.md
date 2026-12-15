# ssh

SSH/SFTP/SCP automation for EZ using Windows OpenSSH (`ssh.exe`, `scp.exe`, `sftp.exe`).

```ez
use "ssh"
```

**Version:** 0.1.0

## Quick Start

```ez
use "ssh"

client = await SshClient.connect("server.example.com", {
    "user": "alice",
    "identity": "C:/Users/alice/.ssh/id_ed25519"
})

res = await client.run("uname -a")
out res["stdout"]

out await client.exec("ls -la /var/www")

await client.upload("site.zip", "/tmp/site.zip")
await client.download("/tmp/report.txt", "report.txt")

code = await client.shell()
```

## Options

| Option | Default | Description |
| --- | --- | --- |
| `host` | required | Remote hostname or IP |
| `user` | `""` | SSH username |
| `port` | `22` | SSH port |
| `identity` | `""` | Private key path (`-i`) |
| `knownHostsFile` | `""` | Custom known_hosts file |
| `strictHostKeyChecking` | `"accept-new"` | OpenSSH host key checking mode |
| `connectTimeoutMs` | `10000` | Connection timeout in ms |
| `batchMode` | `true` | Non-interactive auth (`BatchMode=yes`) |
| `proxyJump` | `""` | Jump host (`-J`) |
| `options` / `extraOptions` | `{}` | Extra `-o Key=Value` options |
| `recursive` | `false` | Recursive `scp -r` for upload/download |
| `sshPath` / `scpPath` / `sftpPath` | auto | Override OpenSSH binary paths |

## API

### `SshClient.connect(hostOrOptions = nil, options = nil)` → `SshClient`
Creates a client from a host string + options dictionary or a single options dictionary.

```ez
client = await SshClient.connect("example.com", {"user": "root", "port": 2222})
client = await SshClient.connect({"host": "example.com", "user": "root"})
```

### `SshClient.available(options = nil)` → `bool`
Returns `true` when the `ssh` executable is available.

### `SshClient.version(options = nil)` → `string`
Returns the OpenSSH version string.

### `client.run(command, options = nil)` → `dict`
Runs a remote shell command/script and returns:

```ez
{
  "stdout": "...",
  "stderr": "...",
  "exitCode": 0,
  "ok": true
}
```

```ez
res = await client.run("df -h")
out res["stdout"]
```

### `client.exec(command, options = nil)` → `string`
Runs a remote command and returns stdout; throws `SshError` on non-zero exit.

```ez
files = await client.exec("ls -1 /home/alice")
```

### `client.shell(options = nil)` / `client.interactive(options = nil)`
Starts an interactive SSH shell in the current console.

```ez
await client.shell({"batchMode": false})
```

### `client.upload(localPath, remotePath, options = nil)` → `true`
Copies a local file to the remote host with `scp`.

```ez
await client.upload("backup.tar.gz", "/home/alice/backup.tar.gz")
await client.upload("folder", "/home/alice/app", {"recursive": true})
```

### `client.download(remotePath, localPath, options = nil)` → `true`
Copies a remote file to the local machine with `scp`.

```ez
await client.download("/var/log/app.log", "app.log")
```

### `client.sftpBatch(batch, options = nil)` → `dict`
Runs SFTP batch commands; returns the same result dictionary as `run`.

```ez
res = await client.sftpBatch("ls -l /tmp\nrm /tmp/old.txt")
```

### `client.list(remotePath = ".", options = nil)` → `dict`
Lists a remote directory with `ls -l`; stdout contains the listing.

```ez
res = await client.list("/home/alice")
out res["stdout"]
```

### `client.disconnect()`
No-op; provided for API symmetry.

## Top-level helpers

```ez
res = await sshRun("example.com", "uptime", {"user": "alice"})
out res["stdout"]

out await sshExec("example.com", "whoami", {"user": "alice"})
```

## Errors

```ez
try {
    await client.exec("exit 1")
} catch (SshError e) {
    out "SSH failed: " + str(e)
}
```

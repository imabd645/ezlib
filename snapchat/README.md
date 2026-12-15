# snapchat

Snapchat Web automation for EZ built on `browser`.

```ez
use "snapchat"
```

**Version:** 0.1.0  
**Dependencies:** `browser`, `image`

## Quick Start

```ez
use "snapchat"

# Login once (opens a visible browser, saves the session in profile/)
await SnapClient.login({"root": "C:/path/to/project"})

# Send today's snap to everyone in config.json
client = await SnapClient.launch({"root": "C:/path/to/project", "headless": true})
client.setLogger(|m| { out m })
result = await client.sendToFriends()
out to_json(result)
await client.close()
```

## Config

```json
{
  "friends": ["Abd"],
  "caption": "Hello!",
  "mode": "camera",
  "camera_source": "fake",
  "batch": true,
  "media_dir": "media",
  "headless": true,
  "min_delay_sec": 4,
  "max_delay_sec": 9,
  "interval_min": 5,
  "start_url": "https://web.snapchat.com/",
  "profile_dir": "profile",
  "logs_dir": "logs",
  "screenshots_dir": "screenshots",
  "default_timeout": 10000
}
```

| Key | Description |
| --- | --- |
| `friends` | Names/usernames to snap |
| `caption` | Caption for camera snaps |
| `mode` | `camera` or `upload` |
| `camera_source` | `fake`, `image`, or `real` |
| `batch` | `true` = one snap to all pending friends |
| `media_dir` | Images for `image` camera or `upload` mode |
| `headless` | Run without a window |
| `min_delay_sec` / `max_delay_sec` | Delay range between friends |
| `interval_min` | Default repeat interval in minutes |
| `start_url` | Snapchat Web URL |
| `profile_dir` | Saved login profile directory |
| `logs_dir` / `screenshots_dir` | Diagnostics directories |
| `state_file` | Optional custom state file path |
| `default_timeout` | Default timeout in ms |

---

## `SnapClient`

### `SnapClient.launch(options = nil)` → `SnapClient`
Also `SnapClient.open(options)`.

Options: `root`, `configPath`, any config key or camelCase alias, `executablePath`, `launchTimeoutMs`.

### `SnapClient.login(options = nil)` → `true`
Opens a visible browser for one-time login and saves the session in the profile.

### Client methods

| Method | Description |
| --- | --- |
| `setLogger(fn)` | Set progress callback |
| `gotoApp()` | Navigate to `start_url` |
| `ensureReady(timeoutMs = 45000)` | Wait for logged-in app |
| `statusDict()` | Config/login/friends/sent-today summary |
| `sendToFriend(friend, options = nil)` | Send to one friend now |
| `sendNow(friend, options = nil)` | Alias of `sendToFriend` |
| `sendToFriends(friends = nil, options = nil)` | Daily-aware send |
| `repeatSend(friends = nil, intervalSec = 300, count = 0, options = nil)` | Repeat sending |
| `inspect(tag = "manual")` | Save screenshot, elements, and DOM |
| `saveFailure(tag)` | Save failure screenshot and elements |
| `close()` | Close the browser |

### `sendToFriends(friends = nil, options = nil)`

Options: `force`, `dryRun`, `noBatch`, `debug`, plus config overrides.

Returns:

```ez
{
  "processed": 1,
  "sent": ["Abd"],
  "failed": [],
  "skipped": [],
  "dryRun": false
}
```

### Examples

```ez
# Send to one friend now
client = await SnapClient.launch({"headless": true})
await client.sendToFriend("Abd", {"caption": "Hi!"})
await client.close()
```

```ez
# Daily send with logging
client = await SnapClient.launch({"headless": true})
client.setLogger(|m| { appendLine("logs/ez_snap.log", "[" + DateTime().format("%H:%M:%S") + "] " + m) })
result = await client.sendToFriends(["Abd", "Bob"])
out "sent=" + to_json(result["sent"]) + " failed=" + to_json(result["failed"])
await client.close()
```

```ez
# Repeat every 10 minutes, 3 times
client = await SnapClient.launch({"headless": true})
result = await client.repeatSend(["Abd"], 600, 3)
await client.close()
```

---

## `SnapUI`

Accessible as `client.ui`, or `SnapUI(page)` for an existing page.

| Method | Description |
| --- | --- |
| `setLogger(fn)` | Set log callback |
| `waitForAny(selectors, timeoutMs = 0, visible = true, limit = 8)` | First matching locator |
| `click(loc, label = "element")` | Click with fallback |
| `dismissCookieBanner()` | Dismiss cookie banner |
| `pageState()` | `"ready"`, `"login"`, or `"loading"` |
| `waitForApp(timeoutMs = 45000)` | Wait for app state |
| `openChat(friend)` | Search and open a chat |
| `webcamReady()` / `hasVideoDevice()` / `waitForWebcam(timeoutMs = 15000)` | Camera checks |
| `openCameraComposer(reopenFriend = "", attempts = 2, perAttemptMs = 15000)` | Open camera composer |
| `openSnapPicker(caption = "", reopenFriend = "")` | Capture and open Send To picker |
| `selectedRecipients()` | Recipient chips in picker |
| `pickerSearchInput()` | Picker search input |
| `pickerItems()` | Picker rows |
| `selectInPicker(friend)` | Tick a recipient |
| `clickSendAndConfirm(sendLoc, timeoutMs = 30000)` | Click Send and confirm |
| `waitUntilGone(loc, timeoutMs = 12000)` | Wait for element removal |
| `sendCameraSnap(caption, expected, friend)` | Send camera snap to a chat |
| `sendBatch(caption, friends)` | Send one snap to many friends |
| `sendChatPhoto(mediaPath)` | Send an image as a chat photo |

---

## `SnapConfig`

```ez
cfg = await SnapConfig.load(rootDir = nil, configPath = nil, overrides = nil)
```

| Method | Description |
| --- | --- |
| `get(key, fallback = nil)` / `set(key, value)` | Read/write config |
| `applyOptions(options)` | Apply API option aliases |
| `clone()` | Copy config |
| `save()` | Save `config.json` |
| `rootPath(relPath)` | Resolve path from root |
| `friends()` | Deduped friends list |
| `profileDir()` / `logsDir()` / `screenshotsDir()` / `mediaDir()` / `startUrl()` / `statePath()` | Resolved paths |

---

## `SnapState`

```ez
state = await SnapState.load(path)
```

Methods: `sentOn(day)`, `isSent(day, friend)`, `markSent(day, friend)`,
`mediaUsed(name)`, `markMedia(name, day)`, `save()`.

---

## `SnapMedia`

```ez
img = await SnapMedia.pick(config, state, today = nil)
frame = await SnapMedia.prepareCameraFrame(config, state, logFn = nil)
```

- `pick` chooses the least-recently-used image from `media_dir`.
- `prepareCameraFrame` converts the picked image to `logs/camera_frame.y4m`.

---

## Errors

`SnapError`, `SnapLoginError`, `SnapCameraError`, `SnapSelectorError`, `SnapSendError`.

```ez
try {
    await client.sendToFriends(["Abd"])
} catch (SnapLoginError e) {
    out "Login required"
} catch (SnapCameraError e) {
    out "Camera error: " + str(e)
} catch (SnapError e) {
    out "Failed: " + str(e)
}
```

# audio

MP3 / WAV / MIDI playback for EZ, via Win32 MCI (`Winmm.dll`).

```ez
use "audio"

music = AudioManager.track("music")
music.play("bg.mp3")

sfx = AudioManager.track("sfx")
sfx.play("hit.mp3", true)   # blocks until it finishes
```

## Install

```
ez install audio
```

Windows only — goes through `Winmm.dll` via MCI. Throws at load time if
`Winmm.dll`, or any of the three functions it needs from it
(`mciSendStringA`, `mciGetErrorStringA`, `PlaySoundA`), can't be found.

## Tracks

Everything plays through a `Track` — its own MCI alias, so several sounds
can run at once without stepping on each other. Get one with
`AudioManager.track(name)`:

```ez
music = AudioManager.track("music")
sfx   = AudioManager.track("sfx")
main  = AudioManager.track()          # no name -> the default track
```

`AudioManager.track(name)` hands back the *same* object every time you ask
for the same name — it won't open a second competing handle to the same
device. Prefer it over constructing `Track(name)` directly.

Two different names are never allowed to collide onto the same underlying
alias silently: `Track`/`AudioManager.track` sanitize a name down to
letters, digits, and underscores for MCI (which can't have spaces or
quotes in an alias), and if two different raw names would sanitize to the
same alias, creating the second one throws instead of quietly taking over
the first one's device.

## Playback

```ez
music.play("bg.mp3")                # start, return immediately
music.play("song.mp3", true)        # block until it finishes
ok = music.play("missing.mp3")      # -> false; see music.lastErrorText()

music.pause()
music.resume()
music.restart()                     # back to the start, keep playing
music.stop()                        # stop and close
```

`.play(filepath, waitForFinish=false)` opens and starts a file, closing
whatever this track had open before. Returns `true` on success; on
failure — including a missing file, checked directly rather than left to
a vague MCI error — the reason is in `.lastErrorText()`.

```ez
ok = music.playFor("song.mp3", 5000)   # play, block up to 5s, or until it finishes
```

`.playFor(filepath, timeoutMs)` blocks until the track finishes or the
timeout elapses, whichever comes first, and returns `true` only if it
actually played to completion in that time. Pausing it mid-wait doesn't
count as "finished."

## Fading

Blocking — there's no background timer here, so a fade is a small sleep
loop that nudges the volume on a schedule.

```ez
music.fadeIn("bg.mp3", 2000)              # ramp 0 -> 1000 over 2s
music.fadeIn("bg.mp3", 2000, 700)         # ramp 0 -> 700 instead
music.fadeOut(1500)                        # ramp down to 0 over 1.5s, then stop()
music.fadeToVolume(300, 1000)              # ramp the *currently playing* track to 300
```

| method | does |
|---|---|
| `.fadeIn(filepath, durationMs, targetVolume=1000, stepMs=50)` | starts silent, plays, ramps up |
| `.fadeOut(durationMs, stepMs=50)` | ramps down, then stops |
| `.fadeToVolume(targetLevel, durationMs, stepMs=50)` | ramps without restarting playback |

## Playlists

```ez
sfx.enqueue("hit.mp3")
sfx.enqueue("combo.mp3")
sfx.enqueueAll(["intro.mp3", "loop.mp3"])

sfx.playQueue()          # blocking — plays every queued file in order
sfx.queueLength()        # how many are left
sfx.clearQueue()
```

`.playQueue()` blocks until every queued file has played to completion.
For a non-blocking queue that auto-advances while you do other things,
combine `.enqueue(...)` with `.onFinished(...)` and `.tick()` — see below.

## Finished callbacks

```ez
music.onFinished(fn(track) { out track.name + " finished" })

while gameRunning {
    AudioManager.tickAll()   # or music.tick() for just this one track
    ...
}
```

audio has no background thread or timer of its own — MCI playback state
can only be observed by asking it, so `onFinished(...)` only fires when
something asks. That something is `.tick()` (or `AudioManager.tickAll()`
for every track at once), and **you have to call it yourself**, once per
frame of your own loop or on your own timer. Nothing here spawns a thread
to call it for you. `.tick()` also auto-advances a track's queue: if
something is enqueued when playback finishes, it starts the next one.

## State

```ez
music.status()        # "playing" | "paused" | "stopped" | "not open"
music.isPlaying()
music.isPaused()
music.isStopped()
music.current()       # filepath currently loaded, or nil
```

## Position, length, seeking

```ez
music.position()          # ms, or -1 if nothing is loaded
music.positionSeconds()   # same, in seconds (float)
music.length()
music.lengthSeconds()

music.seek(30000)         # jump to 30s
music.seekSeconds(30)     # same thing
```

`.seek(...)`/`.seekSeconds(...)` keep playing afterward if the track was
already playing before the seek.

## Volume

```ez
music.volume(500)     # 0-1000, out-of-range values are clamped rather than rejected
music.getVolume()     # -1 if it can't be read
music.mute()
music.unmute()
```

MCI's volume control is driver-dependent — documented for the `waveaudio`
(WAV) driver, but MP3 playback typically runs through `MPEGVideo`, and not
every driver honors `setaudio ... volume` the same way. If volume control
has no audible effect on an MP3 specifically, that's the driver, not this
library — worth confirming on your target machine.

## Diagnostics

```ez
music.lastErrorText()   # reason the last call on this track failed, or ""
```

## `AudioManager`

```ez
AudioManager.track(name = nil)   # get-or-create a track
AudioManager.default()           # the unnamed default track
AudioManager.exists("music")     # true if that name has been created
AudioManager.stopAll()           # stop + close every open track, -> count stopped
AudioManager.tracks()            # names of every track currently open
AudioManager.tickAll()           # tick() every registered track
```

## Playing a WAV without MCI

```ez
playSound("blip.wav")             # non-blocking (default)
playSound("blip.wav", false)      # blocks until it finishes
```

Lower latency than `Track.play()`, good for UI blips — but WAV only,
`PlaySound` can't decode MP3. Not tied to any `Track`; failures go to a
module-level `lastError`-style state rather than any track's
`.lastErrorText()`, since there's no alias involved at all.

## License

MIT
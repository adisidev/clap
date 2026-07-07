# clap

A clock-synced color clapperboard for multicam video sync.
**Live at [adisinghania.com/clap](https://adisinghania.com/clap/).**

Open the page on any two (or ten) devices — an iPad next to camera A, a MacBook
next to camera B — and every screen flips to the **same color at the same
instant**, once per second. Film a clap screen with each camera for a few
seconds, then align the clips on the same color flip in post. No app, no
network link between the devices, no shared physical clapperboard.

## How the clock works

The color is a pure function of wall-clock time:

```
color = PALETTE[ floor(Date.now() / 1000) mod 8 ]
```

`Date.now()` is milliseconds since the Unix epoch (1970-01-01 00:00 UTC), which
has no timezone — so any two devices that agree on the time compute the
identical color index at the identical instant.

The devices never communicate; each just asks its own OS for the time. The
synchronization already happened in the background: macOS, iPadOS, iOS, Android,
and Windows all discipline their clocks against **NTP** (Network Time Protocol)
servers whenever they're online, keeping them within a few tens of milliseconds
of true time — roughly one frame at 30 fps. clap simply makes the internet's
already-synchronized clocks visible.

The palette cycles in SMPTE color-bar order (white → yellow → cyan → green →
magenta → red → blue → black), so the color also tells you `second mod 8`.

## Sync aids in every frame

- **Epoch counter** — the current Unix second is displayed in frame, so a single
  frame carries absolute time, not just relative position.
- **Corner flash markers** — white squares flash for the first 120 ms of every
  second: a high-contrast transition marker even between similar colors.
- **Millisecond sweep bar** — crosses one ruler notch per 100 ms, for sub-second
  alignment from any single frame.
- **Audio ticks** (`tick`) — a short click at every second boundary (2 kHz on
  multiples of ten, 1 kHz otherwise), scheduled against the wall clock via Web
  Audio, for waveform-based alignment.
- **Clock check** (`clock?`) — coarse (±0.5 s) sanity check of the device clock
  against the web server's `Date` headers, in case a device has been offline
  long enough to drift.
- **`full` / `hide`** — fullscreen, and a chrome-free mode (tap to restore).
  The screen is kept awake via the Wake Lock API.

## Caveats

- Accuracy is bounded by NTP sync quality — typically tens of ms, i.e. about a
  frame. A device that has been offline for weeks can drift by much more; the
  `clock?` button exists to catch that.
- The `clock?` estimate itself is coarse (HTTP `Date` headers truncate to whole
  seconds) — it's a sanity check, not a calibration.
- Rolling-shutter cameras and slow displays smear the flip across a frame or
  two; the audio ticks are the more precise signal if you need it.

## Development

One self-contained `index.html`. No build, no dependencies (fonts come from
Google Fonts). Open the file, or serve it with anything:

```
python3 -m http.server
```

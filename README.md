# Arch Linux: PipeWire and PulseAudio Fighting Over Your Sound Card

[![Distro](https://img.shields.io/badge/distro-Arch%20Linux-1793D1?logo=archlinux&logoColor=white)](https://archlinux.org/)
[![PipeWire vs PulseAudio](https://img.shields.io/badge/PipeWire-replaces-PulseAudio-CB0071?logo=pipewire&logoColor=white)](#why-did-everyone-switch-to-pipewire)
[![WirePlumber](https://img.shields.io/badge/session%20manager-WirePlumber-orange)](https://pipewire.pages.freedesktop.org/wireplumber/)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](./LICENSE)
[![Shell](https://img.shields.io/badge/shell-bash-1f425f?logo=gnubash&logoColor=white)](#)

**Symptom:** No sound, choppy sound, or sound that only works in *some*
apps on Arch Linux, even though `aplay -l` sees your sound card fine.

**Cause:** `pipewire` + `wireplumber` and standalone `pulseaudio` are both
installed and running at the same time, and `pipewire-pulse` (the shim
PipeWire needs to actually replace PulseAudio) is missing. Two servers end
up racing for the same ALSA device — PipeWire's own sink sits `SUSPENDED`
while the leftover PulseAudio daemon silently owns the hardware.

If any of this matches what you're seeing, jump straight to
**[`spec.md`](./spec.md)** for the full diagnosis and fix. This README is
the quick-reference version.

---

## Quick diagnosis

Run this first — if you see **both** `pipewire.service` and
`pulseaudio.service` reported as `active (running)`, you have this bug:

```sh
systemctl --user status pipewire pipewire-pulse wireplumber pulseaudio
pactl info | grep "Server Name"
```

- `Server Name: pulseaudio` → standalone PulseAudio has hijacked the socket. **This is the bug.**
- `Server Name: PulseAudio (on PipeWire ...)` → you're fine, PipeWire owns audio correctly.

## TL;DR fix

```sh
# 1. Remove standalone PulseAudio (and pulseaudio-bluetooth, which depends on it)
sudo pacman -Rns pulseaudio-bluetooth pulseaudio

# 2. Install the PipeWire shim that replaces it
sudo pacman -S --needed pipewire-pulse

# 3. Kill any orphaned pulseaudio process left over from before removal
pkill -u "$USER" -x pulseaudio

# 4. Reload and restart the user session's audio services
systemctl --user daemon-reload
systemctl --user restart pipewire wireplumber
systemctl --user start pipewire-pulse.socket

# 5. Confirm PipeWire is now the only server
pactl info | grep "Server Name"
# Expect: Server Name: PulseAudio (on PipeWire <version>)
```

No separate package is needed for Bluetooth audio afterward — PipeWire's
bundled `libspa-bluez5` plugin plus `wireplumber` cover that; there's no
PipeWire equivalent of `pulseaudio-bluetooth` to install.

If step 1 is refused because another package needs `pulse-native-provider`
(seen with `rustdesk`), do not force the removal. `pipewire-pulse` provides
that same dependency and conflicts with `pulseaudio`, so swap them in one
transaction instead:

```sh
sudo pacman -S pipewire-pulse   # answer yes when asked to remove pulseaudio
```

Then continue from step 3. Details and what the follow-up check looked like
are in [`spec.md`](./spec.md).

## Controlling volume after the fix

Use `wpctl` (WirePlumber's CLI) rather than `pactl`/`amixer`:

```sh
wpctl get-volume @DEFAULT_AUDIO_SINK@
wpctl set-volume @DEFAULT_AUDIO_SINK@ 50%
wpctl set-volume @DEFAULT_AUDIO_SINK@ 5%+
wpctl set-volume @DEFAULT_AUDIO_SINK@ 5%-
wpctl set-mute   @DEFAULT_AUDIO_SINK@ toggle
```

Or install a GUI mixer:

```sh
sudo pacman -S pavucontrol
```

## Why this happens

Some systems end up with both stacks installed — a leftover from an older
install, a package that pulled in `pulseaudio` as a dependency, or a
half-finished PipeWire migration. Arch enables both `pipewire.socket` and
`pulseaudio.socket`/`.service` independently; nothing stops both from being
active at once, and whichever one binds `/run/user/<uid>/pulse/native`
first "wins" for any given app, which is what produces the inconsistent,
per-application audio behavior.

The full writeup — including the exact commands used to diagnose this on a
live system, both pacman dependency failures, and the stale socket issue you
can hit after removal — is in **[`spec.md`](./spec.md)**.

## Why did everyone switch to PipeWire?

PipeWire didn't just patch PulseAudio — it replaced **two** separate
subsystems at once: PulseAudio (consumer audio) and JACK (low-latency
pro-audio routing), plus it took on video/screen-capture routing that
neither of them ever handled. That's the main reason distros moved to it
as the default.

- **One server instead of two.** Before PipeWire, a musician or streamer
  who needed low-latency routing had to run JACK *alongside* PulseAudio and
  bridge the two (`pulseaudio-module-jack`, `pajackconnect`, etc.) — fragile
  and a common source of exactly this kind of "two servers, one sound card"
  conflict. PipeWire's graph-based routing (architecturally borrowed from
  JACK) gives everyone real-time-capable audio by default, so JACK apps
  (Ardour, Bitwig, Reaper) and consumer apps (Firefox, Spotify, Discord)
  can share one graph with no bridging.

- **Video and screen capture too.** PipeWire is also the thing that makes
  screen sharing / window capture work correctly on Wayland (via
  `xdg-desktop-portal`). PulseAudio never touched video at all, so on
  Wayland desktops PipeWire effectively became mandatory infrastructure,
  not just an audio choice.

- **Built for the Flatpak/sandboxing era.** PipeWire was designed around
  portal-based permission prompts — a sandboxed Flatpak app has to be
  granted access to a mic, camera, or screen rather than opening the
  device node directly. PulseAudio's model predates sandboxing entirely and
  has no equivalent.

- **Drop-in compatibility shims.** Rather than requiring every app to be
  rewritten, PipeWire ships `pipewire-pulse`, `pipewire-jack`, and
  `pipewire-alsa` — libraries that impersonate PulseAudio's, JACK's, and
  ALSA's APIs respectively. Existing apps keep working unmodified against
  whichever API they already spoke. **`pipewire-pulse` is exactly the
  package missing in the bug this repo documents** — without it, PipeWire
  has no Pulse-compatible socket to offer, so a leftover real `pulseaudio`
  daemon fills the gap and conflicts with it.

- **More reliable Bluetooth.** PipeWire's Bluetooth handling (via
  WirePlumber + `libspa-bluez5`) generally does better codec negotiation
  (aptX, aptX HD, LDAC, AAC) and profile switching (A2DP ↔ HSP/HFP) than
  PulseAudio's Bluetooth module, which was a frequent pain point
  (mono-only mic profiles randomly sticking, slow reconnects).

- **PulseAudio's development had slowed.** By the time PipeWire matured,
  PulseAudio saw far less active development. PipeWire, backed largely by
  Wim Taymans (also the author of GStreamer) and Red Hat, became the
  actively maintained path forward, which is why Fedora led the switch
  (default since Fedora 34), followed by Arch, Ubuntu (22.04+), and most
  other major distros.

| | PulseAudio | JACK | PipeWire |
|---|---|---|---|
| Consumer audio (desktop apps) | ✅ | ❌ | ✅ |
| Low-latency / pro-audio routing | ❌ | ✅ | ✅ |
| Video / screen-capture routing | ❌ | ❌ | ✅ |
| Sandboxed app permissions (Flatpak portals) | ❌ | ❌ | ✅ |
| Drop-in API compat with the others | — | — | ✅ (via shims) |
| Active upstream development | Slowed | Niche/stable | Active |

The irony of this repo: the exact mechanism that makes PipeWire compatible
with everything (the `pipewire-pulse` shim) is also the thing you can end
up *missing* mid-migration, which produces the two-servers-one-soundcard
conflict documented above.

## License

[AGPL-3.0](./LICENSE)

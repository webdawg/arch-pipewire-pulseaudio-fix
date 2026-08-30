# Arch Linux: PipeWire and PulseAudio Fighting Over Your Sound Card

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
live system, the dependency-conflict error pacman throws, and the stale
socket issue you can hit after removal — is in **[`spec.md`](./spec.md)**.

## License

[AGPL-3.0](./LICENSE)

# Arch Linux: PipeWire and PulseAudio Running Simultaneously (No / Broken Sound)

## Symptom

On Arch Linux, audio is silent, choppy, or inconsistent between applications.
`aplay -l` shows the sound card correctly, but PipeWire's own sink sits in a
`SUSPENDED` state while a separate PulseAudio daemon is actually holding the
hardware.

## Root Cause

Both audio stacks were installed and enabled at once:

- `pipewire.service` + `wireplumber.service` (PipeWire + session manager) — running
- `pulseaudio.service` (standalone PulseAudio) — also running
- `pipewire-pulse` (the PipeWire shim that provides the Pulse-compatible
  socket) — **not installed**

Because `pipewire-pulse` wasn't present, PipeWire had no way to expose the
`/run/user/<uid>/pulse/native` socket. Real PulseAudio filled that gap
instead, grabbed the ALSA card, and left PipeWire's own sink orphaned
(`SUSPENDED`). Every app connecting via the Pulse client library ended up
talking to whichever daemon won the race, producing inconsistent or missing
sound.

Diagnostic commands used to confirm this:

```sh
systemctl --user status pipewire pipewire-pulse wireplumber pulseaudio
pactl info | grep "Server Name"      # showed plain "pulseaudio", not PipeWire
pactl list short sinks               # pipewire's alsa sink: SUSPENDED
aplay -l                             # hardware card present and correct
pacman -Qs '^pulseaudio$|^pipewire-pulse$|^pipewire$|^wireplumber$'
```

## Fix

1. Remove standalone PulseAudio. `pulseaudio-bluetooth` depends on
   `pulseaudio`, so both must be removed in the same transaction:

   ```sh
   sudo pacman -Rns pulseaudio-bluetooth pulseaudio
   ```

2. Install the PipeWire Pulse-compatible shim:

   ```sh
   sudo pacman -S --needed pipewire-pulse
   ```

3. Kill any orphaned PulseAudio process left running from before the package
   removal — removing the package does not stop an already-running daemon
   whose systemd unit file just disappeared:

   ```sh
   pkill -u "$USER" -x pulseaudio
   ```

4. (1st-time setups only) If `pipewire-pulse.socket` shows `inactive (dead)`
   afterward, a stale socket file can block activation. Force a rebind:

   ```sh
   systemctl --user daemon-reload
   systemctl --user restart pipewire wireplumber
   systemctl --user start pipewire-pulse.socket
   ```

5. Verify PipeWire is now the sole audio server:

   ```sh
   pactl info | grep "Server Name"
   # => Server Name: PulseAudio (on PipeWire 1.6.8)
   ```

   And that the sink is healthy:

   ```sh
   pactl list short sinks
   # => ... alsa_output.pci-....analog-stereo  PipeWire  ...  RUNNING (or SUSPENDED when idle)
   ```

Bluetooth audio needs no separate package under this setup — PipeWire's
built-in `libspa-bluez5` plugin (bundled with the `pipewire` package) and
`wireplumber` handle Bluetooth profiles directly; `pulseaudio-bluetooth` is
not replaced by anything else.

## Volume Control After the Fix

Native WirePlumber CLI (preferred over `pactl` on PipeWire):

```sh
wpctl get-volume @DEFAULT_AUDIO_SINK@
wpctl set-volume @DEFAULT_AUDIO_SINK@ 50%
wpctl set-volume @DEFAULT_AUDIO_SINK@ 5%+
wpctl set-volume @DEFAULT_AUDIO_SINK@ 5%-
wpctl set-mute   @DEFAULT_AUDIO_SINK@ toggle
```

GUI mixer:

```sh
sudo pacman -S pavucontrol
```

## Takeaway

Never run standalone `pulseaudio` alongside `pipewire` + `wireplumber` on
Arch. Pick one stack. If migrating to PipeWire, install `pipewire-pulse` and
fully remove `pulseaudio` (and `pulseaudio-bluetooth`) in the same
transaction, then confirm no orphaned PulseAudio process survives the
package removal.

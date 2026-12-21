# Troubleshooting

## No sound or no enhancement

1. Ensure the engine is active and the GUI connects.
2. In system sound settings, choose CFX Audio as the default playback output.
3. Inside the Control Centre select the physical output you want to hear.
4. Verify enhancement is enabled, system volume is not muted and the physical device is connected.
5. If needed, restart the engine; this can briefly interrupt playback.

For a native package, inspect the engine and audio graph:

```bash
systemctl --user status cfx-audio.service --no-pager
cfx-audio-cli --status
wpctl status
```

To restart or stop the installed user service deliberately:

```bash
systemctl --user restart cfx-audio.service
# To stop processing and restore the previous default output:
systemctl --user stop cfx-audio.service
```

If routing is still incorrect, select your usual physical output in system sound settings. On normal engine shutdown the previous output should be restored. Do not start a second manual engine while the managed engine is already running.

## Graphics issues on X11

### Renderer selection

**Wayland is the preferred session.** Under Automatic renderer mode, Alpha 5 selects software OpenGL on X11 and leaves the normal renderer selection in place on Wayland. A compatibility notice appears when software mode is automatically activated on X11, unless explicitly overridden.

Go to **Settings → Appearance → Graphics renderer** to choose Automatic, Vulkan, OpenGL or Software OpenGL. Restart only the Control Centre to apply a change; background audio processing can continue.

Explicit launch overrides remain available:

```bash
LIBGL_ALWAYS_SOFTWARE=1 WGPU_BACKEND=gl cfx-audio
WGPU_BACKEND=gl cfx-audio
WGPU_BACKEND=vulkan cfx-audio
```

Hardware OpenGL or Vulkan may not work on every system. Software rendering may have higher CPU usage or visualizer limitations. See [development documentation](https://github.com/JoeSparkx-Software/CFX-Audio/blob/main/docs/DEVELOPMENT.md) for diagnostics.

On a physical Mint 22.3 laptop with legacy Radeon graphics, software OpenGL corrected corruption but the visualizer did not render. This remains an open investigation. Wayland is preferred.

## Applet missing or not updating

Use a native package in COSMIC/Wayland, go to Settings → Applets, select the official provider and register it on a panel or dock. Registration status is not process health. Refresh the status and check COSMIC panel settings. Removing an applet does not stop audio processing.

If you have an old development applet in ~/.local/bin or ~/.local/share/applications, inspect which executable and desktop entry are actually being used before changing files.

```bash
command -v cfx-applet-cosmic
command -v cfx-audio
printf 'Desktop: %s\nSession: %s\n' "$XDG_CURRENT_DESKTOP" "$XDG_SESSION_TYPE"
```

## APT package not found or signature error

Confirm the source uses suite preview, component main, the correct architecture and Signed-By pointing to /etc/apt/keyrings/cfx-audio.gpg.

```bash
sudo apt update
apt-cache policy cfx-audio
dpkg --print-architecture
```

Use the [installation instructions](https://github.com/JoeSparkx-Software/CFX-Audio/wiki/Installation-and-Updates) to verify the signing key and configure the source. Do not add trusted=yes, disable signature verification or install packages for another architecture. Check distribution dependency compatibility.

## Report a reproducible problem

Use [GitHub Issues](https://github.com/JoeSparkx-Software/CFX-Audio/issues). Include version, distribution, desktop, session type, CPU architecture, package format, GPU/audio hardware, steps to reproduce and expected/actual results.

```bash
journalctl --user -u cfx-audio.service --no-pager -n 100
```

Review diagnostic output for personal information before posting. See [Compatibility and testing](https://github.com/JoeSparkx-Software/CFX-Audio/wiki/Compatibility-and-Testing) for testing instructions.

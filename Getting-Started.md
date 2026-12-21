# Getting started

Install CFX Audio using the [installation guide](https://github.com/JoeSparkx-Software/CFX-Audio/wiki/Installation-and-Updates).

## First-time audio setup

After installing and launching CFX Audio:

1. Open your desktop environment's system sound settings.
2. Select **CFX Audio** as the system audio output.
3. Select your desired physical playback device within CFX Audio.

Automatic routing is disabled by default to respect your existing
system audio configuration.

To enable automatic routing:

1. Open CFX Audio settings.
2. Select **Audio**.
3. Enable **Automatic routing**.
4. Restart the audio engine.

CFX Audio will then automatically become the system output
whenever its audio engine starts.

Optionally enable **Start at login** under General settings.

Closing the Control Centre or removing a panel applet does not stop audio enhancement.
Stopping the audio engine normally restores the previous system output.

## When the Control Centre is closed

The background engine is separate from the graphical application. Closing the window does not stop processing; reopening it reconnects to the engine. The enhancement toggle is different from stopping the service.

Use the physical output selector in CFX Audio to choose speakers, headphones or another available device. The project supports Bluetooth detection and fallback when active outputs disconnect, but different devices may behave differently.

## Configuration and backup

Settings are normally placed under ~/.config/cfx-audio/ (or $XDG_CONFIG_HOME/cfx-audio if set).

| File | Contents |
|---|---|
| settings.json | Engine and audio configuration |
| presets.json | Custom presets |
| appearance.json | Colour theme, rendering and appearance preferences |
| updates.json | Update-checking preferences |

For a consistent backup, close the Control Centre and stop the engine from the application or user service first. Be aware that stopping it interrupts processing.

```bash
CONFIG="${XDG_CONFIG_HOME:-$HOME/.config}/cfx-audio"
BACKUP="$HOME/cfx-audio-backup-$(date +%Y%m%d-%H%M%S)"
if [ -d "$CONFIG" ]; then
    mkdir -m 700 "$BACKUP"
    cp -a "$CONFIG/." "$BACKUP/"
fi
```

Restart the engine/GUI when you are ready to resume. Do not overwrite active config with a backup while the app or engine is writing settings.

Next: [Control Centre](https://github.com/JoeSparkx-Software/CFX-Audio/wiki/Control-Centre) or [COSMIC panel applet](https://github.com/JoeSparkx-Software/CFX-Audio/wiki/COSMIC-Applet).

# Command-line reference

The installed CFX Audio CLI (cfx-audio-cli) communicates with the existing engine using its local Unix socket. The Control Centre executable (cfx-audio) is a graphical application.

```bash
cfx-audio-cli --status
cfx-audio-cli --help
```

For the experimental portable AppImage:

```bash
./CFX-Audio.AppImage --cli --status
```

Use its actual filename. Consult the [source command-line reference](https://github.com/JoeSparkx-Software/CFX-Audio/blob/main/docs/COMMAND_LINE_OPTIONS.md) for native development binary locations. Do not launch a second manual engine when one is running.

## Status and monitoring

    cfx-audio-cli --status
    cfx-audio-cli --spectrum
    cfx-audio-cli --list-presets

## Enhancement control

    cfx-audio-cli --power=1
    cfx-audio-cli --power=0

## Presets

    cfx-audio-cli --preset="Music"

## Audio effects

    cfx-audio-cli --set_effect="bass:8,clarity:5"

Effect values range from 0 to 10.

Supported effect names and aliases:

- fidelity / clarity
- ambience
- surround
- dynamicboost / dynamic_boost
- bass / bassboost / bass_boost

## Equalizer

    cfx-audio-cli --num_bands=15
    cfx-audio-cli --reset_eq
    cfx-audio-cli --set_band_gain="0:3,1:-2"
    cfx-audio-cli --set_band_freq="0:25"

Supported equalizer band counts are 5, 10, 15, 20 and 31.

Band indices are zero-based.

Additional controls:

    cfx-audio-cli --balance=0
    cfx-audio-cli --master_gain=-3
    cfx-audio-cli --filter_q=1.5
    cfx-audio-cli --volume_leveling=2

## Help

    cfx-audio-cli --help

For GUI renderer options see [Troubleshooting](https://github.com/JoeSparkx-Software/CFX-Audio/wiki/Troubleshooting).

# Architecture and DSP

CFX Audio combines the established open-source FxSound DSP engine with native Linux integration, a Rust/libcosmic graphical Control Centre and a local Unix socket control interface.

## Audio path

The audio engine runs independently of the graphical interface. Applications send audio to the CFX Audio virtual PipeWire output. The engine processes that audio and forwards it to the selected physical playback device.

```mermaid
flowchart LR
    A[Linux applications] --> B[CFX virtual audio device]
    B --> C[DSP processing]
    C --> D[Physical audio output]
    E[Control Centre] <-->|Local IPC| C
    F[COSMIC applet] <-->|Shared engine client| C
```

Closing the graphical interface does not stop audio processing. The interface can be reopened whenever sound settings need to be adjusted.

## Components

| Component | Responsibility |
|---|---|
| dsp and audiopassthru | Existing/adapted processing and supporting audio utilities |
| linux and native | PipeWire routing, engine and control IPC |
| cfx-audio-core | Shared Rust engine client and models |
| cfx-audio | Control Centre, settings and applet management |
| cfx-ui-theme | Shared palettes and logo styling |
| cfx-applet-core | Desktop-independent controls and provider discovery |
| cfx-applet-cosmic | Native COSMIC panel applet |

Applets use the same audio engine; they do not instantiate a separate DSP pipeline. System playback volume controls are separate from DSP master gain.

## DSP research

An independent DSP engine is a long-term exploratory direction, not a commitment to replace FxSound. Any future implementation should be independently designed, benchmarked and reviewed for licensing, real-time stability and quality while preserving existing attribution.

[Development documentation](https://github.com/JoeSparkx-Software/CFX-Audio/blob/main/docs/DEVELOPMENT.md) · [DSP tutorial](https://github.com/JoeSparkx-Software/CFX-Audio/blob/main/docs/DSP_TUTORIAL.md) · [Roadmap](https://github.com/JoeSparkx-Software/CFX-Audio/blob/main/ROADMAP.md)

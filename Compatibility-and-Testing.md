# Compatibility and testing

## Desktop compatibility

| Environment | Testing status |
| --- | --- |
| Pop!_OS / COSMIC | Primary development environment; native applet available |
| Ubuntu / GNOME | Previously tested |
| Kubuntu / KDE Plasma | Community report: Alpha 4 DEB and AppImage working on Kubuntu 26.10 |
| Fedora / KDE Plasma | Previously tested |
| Linux Mint / Cinnamon (X11) | Physical Mint 22.3 legacy Radeon laptop: software OpenGL corrected observed graphical corruption; spectrum visualizer did not render in that test |
| Linux Mint / Cinnamon (Wayland) | Later maintainer test reported working GUI on the laptop |

These reports are not a guarantee for every hardware configuration or Alpha 5 build. Applet support is separate from Control Centre compatibility.

## Package and architecture status

| Package | Status |
|---|---|
| AMD64 DEB | Signed APT preview repository; download and reinstallation verified on Pop!_OS |
| ARM64 DEB | Native CI build and signed APT package; physical audio/DSP testing outstanding |
| x86_64 RPM | Native package; further compatibility testing welcome |
| x86_64 Arch | Experimental native package |
| x86_64 AppImage | Experimental portable package |

APT packages require glibc 2.39 or newer and compatible PipeWire/systemd dependencies. A DEB format alone does not guarantee support for an older distribution. Flatpak and Snap are not planned by the maintainer. Independent native applet support outside COSMIC is community-led.

## Help test CFX Audio

We welcome reports of success as well as faults. Physical ARM64 Linux testers are particularly useful. Do not infer real-time audio performance from cross-architecture emulation alone.

Run the [current testing checklist](https://github.com/JoeSparkx-Software/CFX-Audio/blob/main/docs/TESTING.md) for installation, audio routing, effects, presets, EQ, applet persistence, themes, renderer selection, removal and restoration. Include distribution, desktop, CPU architecture, graphics/audio hardware and exact version.

[Testing guide](https://github.com/JoeSparkx-Software/CFX-Audio/blob/main/docs/TESTING.md) · [Roadmap](https://github.com/JoeSparkx-Software/CFX-Audio/blob/main/ROADMAP.md) · [GitHub Discussions](https://github.com/JoeSparkx-Software/CFX-Audio/discussions)

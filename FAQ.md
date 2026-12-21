# Frequently asked questions

**Is CFX Audio free?** Yes. It is open-source software under AGPL-3.0-or-later. Donations are optional; no audio effects are paywalled.

**Does it need COSMIC?** No. COSMIC is the primary development desktop and official panel applet target. The Control Centre can be used on other compatible desktops. See [Compatibility](https://github.com/JoeSparkx-Software/CFX-Audio/wiki/Compatibility-and-Testing).

**Does it work on X11?** Alpha 5 Automatic graphics mode chooses software OpenGL on X11. Wayland is preferred. Hardware combinations still need testing.

**Does closing the Control Centre stop sound enhancement?** No. The engine runs independently. Stop the engine deliberately to end processing.

**Can I use Bluetooth or headphones?** CFX Audio can select a connected physical output, including Bluetooth devices. Availability and fallback depend on the host audio environment.

**How do I get updates?** On compatible Debian-based systems register the signed preview APT repository. Other packages are available via GitHub Releases. See [Installation and updates](https://github.com/JoeSparkx-Software/CFX-Audio/wiki/Installation-and-Updates).

**Is ARM64 supported?** ARM64 Debian builds are experimental. CI has passed; physical audio and DSP validation are still needed.

**Are Snap and Flatpak available?** They are not planned maintainer-led distribution targets. Native packages are preferred for system audio and service integration.

**Is this the official FxSound application?** No. CFX Audio is an independent Linux application building on the open-source FxSound DSP foundation. It is not affiliated with System76.

**How do I report a bug?** Use [GitHub Issues](https://github.com/JoeSparkx-Software/CFX-Audio/issues) with the details in [Troubleshooting](https://github.com/JoeSparkx-Software/CFX-Audio/wiki/Troubleshooting).

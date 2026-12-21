# COSMIC panel applet

The official applet targets COSMIC on Wayland and is bundled with native CFX Audio packages. Portable AppImage mode does not include native applet registration.

![Native COSMIC applet](https://joesparkx-software.github.io/cfx-audio/assets/applet2.png)

## Add or remove the applet

Install a native CFX Audio package, then open **CFX Audio Control Centre → Settings → Applets**.

1. Select **CFX Audio - Cosmic / Wayland** from the applet provider dropdown.
2. Choose an available panel or dock.
3. Select **Start applet** to register it with COSMIC.
4. Select **Stop applet** to remove the registration, or **Refresh status** to read the current panel configuration.

Registration is retained by COSMIC across desktop sessions. Stopping the applet does not stop audio processing. You can also add or remove it through COSMIC Settings → Panel or Dock → Applets. Applet integration is not included in portable AppImage mode.

COSMIC/Wayland is the only officially managed applet backend. Community-developed integrations can advertise their compatibility for discovery, but require their own desktop management implementation. A detected desktop entry does not prove that a community applet is runnable.

## Available controls

- Enable or disable enhancement.
- System volume from 0 to 150% and mute. Volumes above 100% can produce distortion and unexpectedly loud playback.
- Select the physical playback device.
- Choose a factory or custom sound preset.
- Open the CFX Audio Control Centre.
- View About information.

![Applet About page](https://joesparkx-software.github.io/cfx-audio/assets/about2.png)

The panel icon is monochrome; the popup reads the saved CFX colour palette. COSMIC owns registration persistence and applet process lifecycle. The audio engine continues processing when the applet is removed.

Other desktop applets may be contributed using the shared discovery and control infrastructure. Alpha 5 only manages the official COSMIC backend; a discovered community provider is not evidence that its executable or lifecycle adapter works.

[Applet developer documentation](https://github.com/JoeSparkx-Software/CFX-Audio/blob/main/docs/APPLET_DEVELOPMENT.md)

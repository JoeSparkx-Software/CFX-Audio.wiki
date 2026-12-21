# Development and contributing

CFX Audio is open source under AGPL-3.0-or-later. Community contributions, bug fixes, testing, packaging and desktop integrations are welcome.

## Recommended entry points

- [Contributing guidelines](https://github.com/JoeSparkx-Software/CFX-Audio/blob/main/CONTRIBUTING.md)
- [Development setup and build requirements](https://github.com/JoeSparkx-Software/CFX-Audio/blob/main/docs/DEVELOPMENT.md)
- [Native applet architecture and provider registration](https://github.com/JoeSparkx-Software/CFX-Audio/blob/main/docs/APPLET_DEVELOPMENT.md)
- [Testing checklist](https://github.com/JoeSparkx-Software/CFX-Audio/blob/main/docs/TESTING.md)
- [Packaging and release documentation](https://github.com/JoeSparkx-Software/CFX-Audio/blob/main/docs/PACKAGING.md)
- [Roadmap](https://github.com/JoeSparkx-Software/CFX-Audio/blob/main/ROADMAP.md)

The source repository is authoritative for build commands, pinned dependencies, CI and architecture-specific prerequisites. Use the documentation at the commit or release you are developing against rather than assuming a Wiki page applies to all branches.

## Branches

main represents published development milestones and maintenance documentation. develop is the ongoing integration branch; feature branches support focused changes. Follow the current CONTRIBUTING guidance for pull requests.

## Community desktop integrations

The desktop-independent applet controller and provider registry support contribution of additional desktop integrations. COSMIC/Wayland is the only officially managed backend. Use a unique desktop entry and avoid arbitrary command dispatch from discovery metadata.

[Architecture and DSP](https://github.com/JoeSparkx-Software/CFX-Audio/wiki/Architecture-and-DSP) · [Packaging and releases](https://github.com/JoeSparkx-Software/CFX-Audio/wiki/Packaging-and-Releases)

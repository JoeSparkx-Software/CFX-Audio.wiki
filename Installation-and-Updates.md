# Installation and updates

Install through the official signed APT repository on compatible Debian-based distributions, or download packages from [GitHub Releases](https://github.com/JoeSparkx-Software/CFX-Audio/releases).

| Distribution format | Architecture | Status |
| --- | --- | --- |
| DEB | amd64 (x86_64) | Official native package |
| RPM | x86_64 | Official native package |
| Arch Linux package | x86_64 | Experimental; desktop validation ongoing |
| AppImage | x86_64 | Experimental portable package |
| DEB | arm64 (AArch64) | Experimental build target; native hardware testing needed |

Download only packages available for your architecture on the release page. ARM64 builds are not yet confirmed on physical ARM64 audio hardware. See [packaging documentation](https://github.com/JoeSparkx-Software/CFX-Audio/blob/main/docs/PACKAGING.md) for limitations.

### Ubuntu, Pop!_OS and compatible Debian-based distributions

#### Install from the APT repository

The official signed CFX Audio APT repository is the recommended installation
method for compatible Debian-based distributions.

- AMD64 (x86_64): supported package architecture.
- ARM64 (AArch64): experimental; native hardware testing is ongoing.
- Current release channel: `preview`.

Ensure `curl` and `gnupg` are installed (`sudo apt install curl gnupg`),
then run the following in Bash:

```bash
(
    set -euo pipefail

    BASE="https://joesparkx-software.github.io/CFX-Audio-APT"
    FPR="696831E29CEB5954E4B8F6149B48062B6BD91772"
    ARCH="$(dpkg --print-architecture)"

    case "$ARCH" in
        amd64) ;;
        arm64) echo "Warning: ARM64 support is experimental." ;;
        *) echo "Unsupported architecture: $ARCH"; exit 1 ;;
    esac

    KEY="$(mktemp)"
    trap 'rm -f "$KEY"' EXIT

    curl -fsSL "$BASE/cfx-audio.gpg" -o "$KEY"

    ACTUAL="$(gpg --batch --show-keys --with-colons "$KEY" |
        awk -F: '$1=="pub"{p=1;next} $1=="fpr"&&p{print $10;p=0}')"

    if [[ "$ACTUAL" != "$FPR" ]]; then
        echo "Signing key verification failed."
        exit 1
    fi

    sudo install -Dm644 "$KEY" /etc/apt/keyrings/cfx-audio.gpg

    sudo tee /etc/apt/sources.list.d/cfx-audio.sources >/dev/null <<EOF
Types: deb
URIs: $BASE/
Suites: preview
Components: main
Architectures: $ARCH
Signed-By: /etc/apt/keyrings/cfx-audio.gpg
EOF

    sudo apt update
    sudo apt install cfx-audio
)
```

Future CFX Audio updates are available through your normal package manager:

```bash
sudo apt update
sudo apt install --only-upgrade cfx-audio
```

Only preview releases are currently published. The packages require compatible
system libraries, including glibc 2.39 or newer, PipeWire and systemd;
older distributions may not be compatible.

APT repository registration, package download and reinstallation have been tested on Pop!_OS (amd64).
Fresh installation, upgrades between versions and physical ARM64 testing remain
verification priorities.

Repository: [CFX Audio APT](https://github.com/JoeSparkx-Software/CFX-Audio-APT)

#### Manual DEB installation

After verifying the release checksums, run the applicable command from a directory containing a single matching package:

```bash
sudo apt install ./cfx-audio_*_amd64.deb
```

For an experimental ARM64 release asset, if available:

```bash
sudo apt install ./cfx-audio_*_arm64.deb
```

### Fedora

Import the release signing key after verifying its fingerprint as described below.

```bash
sudo rpmkeys --import RPM-GPG-KEY-CFXAudio.asc
rpmkeys --checksig cfx-audio-*.x86_64.rpm
sudo dnf install ./cfx-audio-*.x86_64.rpm
```

### Arch Linux (experimental)

```bash
sudo pacman -U ./cfx-audio-*-x86_64.pkg.tar.zst
```

### AppImage (experimental)

```bash
chmod +x ./CFX-Audio-*-x86_64.AppImage
./CFX-Audio-*-x86_64.AppImage
```

The AppImage uses host PipeWire and systemd user services; it is not a sandbox. It does not install the native COSMIC applet or support automatic engine startup at login. Keep the AppImage at a stable path while its engine is running.

### Release authenticity and integrity

Official release downloads include signed SHA256 checksums and
a digitally signed RPM package.

Release signing key fingerprint:

```text
6968 31E2 9CEB 5954 E4B8 F614 9B48 062B 6BD9 1772
```

Download the release assets into the same directory.

Display the public key fingerprint:

```bash
gpg --show-keys --fingerprint RPM-GPG-KEY-CFXAudio.asc
```

Confirm that the fingerprint matches the project's published signing
key fingerprint before importing the key.

```bash
gpg --import RPM-GPG-KEY-CFXAudio.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
sha256sum --ignore-missing -c SHA256SUMS
```

Check that the signature is valid, belongs to the expected signing key
and that your downloaded package is listed as OK before installation.

> If GitHub has changed an asset filename (for example replacing a tilde with a dot), rename the local download to the exact filename listed in SHA256SUMS before checking it. A successful checksum for another asset does not verify your package. Do not bypass a failed signature or missing package checksum.

## Updates and removal

APT users receive preview releases using normal APT package management. Users of other package formats should obtain an approved release and repeat their package manager's install or upgrade procedure. Avoid mixing package formats for the same installation.

To remove the native package use the package manager that installed it:

```bash
sudo apt remove cfx-audio
# Or on Fedora:
sudo dnf remove cfx-audio
# Or on Arch:
sudo pacman -R cfx-audio
```

If you also want to stop receiving APT updates, remove the source and repository-specific key:

```bash
sudo rm /etc/apt/sources.list.d/cfx-audio.sources
sudo rm /etc/apt/keyrings/cfx-audio.gpg
sudo apt update
```

Application preferences and presets are separate from installed binaries. Back them up before deleting configuration manually: [Configuration and backup](https://github.com/JoeSparkx-Software/CFX-Audio/wiki/Getting-Started).

## Migration from Cosmic Audio FX

CFX Audio was renamed from Cosmic Audio FX to establish an independent
project identity.

Before installing CFX Audio, close the previous application and stop
its background service:

```bash
systemctl --user disable --now cosmic-audio-fx.service
```

Remove the previous package using your distribution's package manager:

- Debian-based distributions: `sudo apt remove cosmic-audio-fx`
- Fedora: `sudo dnf remove cosmic-audio-fx`

To preserve existing preferences and presets, copy the retained
configuration before launching CFX Audio for the first time:

```bash
CONFIG="${XDG_CONFIG_HOME:-$HOME/.config}"

install -d -m 700 "$CONFIG/cfx-audio"

for name in settings.json presets.json appearance.json updates.json; do
    if [ -f "$CONFIG/cosmic-audio-fx/$name" ] &&
       [ ! -e "$CONFIG/cfx-audio/$name" ]; then
        cp -p -- "$CONFIG/cosmic-audio-fx/$name" "$CONFIG/cfx-audio/$name"
    fi
done
```

Existing CFX Audio settings will not be overwritten. The original
configuration remains available as a backup.

After installation, select CFX Audio as your audio output and
re-enable startup at login if desired.

For source builds, see [Development and contributing](https://github.com/JoeSparkx-Software/CFX-Audio/wiki/Development-and-Contributing). Next: [first-time audio setup](https://github.com/JoeSparkx-Software/CFX-Audio/wiki/Getting-Started).

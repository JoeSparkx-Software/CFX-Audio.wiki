# Packaging and releases

The project builds native DEB, RPM and Arch packages plus experimental AppImage. ARM64 is currently a native CI target for Debian packaging only.

All public release packages originate from verified CI artifacts and are signed and approved by the maintainer. Public CI builds are not equivalent to approved releases.

## APT repository

The signed preview repository hosts AMD64 and experimental ARM64 packages. [Public installation page](https://joesparkx-software.github.io/CFX-Audio-APT/) · [Repository](https://github.com/JoeSparkx-Software/CFX-Audio-APT).

The maintainer publishes an approved prerelease, then uses packaging/publish-apt.sh to validate matching release manifests, generate per-architecture indexes and sign repository metadata locally. Check mode stages and verifies without updating the live checkout. Publish mode requires an explicit instruction and pushes the APT repository. The real-key check passed for Alpha 5; the first live next-version publication and upgrade remain outstanding.

Private signing keys remain local and must never be committed or sent to CI.

## Maintainer references

The authoritative workflow, commands, limitations and release checklist live in the source repository:

- [Packaging guide](https://github.com/JoeSparkx-Software/CFX-Audio/blob/main/docs/PACKAGING.md)
- [Release signing script](https://github.com/JoeSparkx-Software/CFX-Audio/blob/main/packaging/sign-release.sh)
- [APT publisher](https://github.com/JoeSparkx-Software/CFX-Audio/blob/main/packaging/publish-apt.sh)
- [Main CI workflow](https://github.com/JoeSparkx-Software/CFX-Audio/blob/main/.github/workflows/ci.yml)
- [ARM64 CI workflow](https://github.com/JoeSparkx-Software/CFX-Audio/blob/main/.github/workflows/arm64.yml)

This Wiki deliberately links to version-controlled release instructions instead of maintaining a second operational checklist.

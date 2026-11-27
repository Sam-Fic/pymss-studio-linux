# Pymss Studio — unofficial Linux DEB packaging

This repository is an **unofficial packaging fork** of [pymss-project/pymss-studio](https://github.com/pymss-project/pymss-studio).
It builds Ubuntu / Debian-family `.deb` packages for a project that, upstream, only ships a Linux AppImage.

- Packaging workflow and scripts are adapted from [ChrisTorng/pymss-studio-linux](https://github.com/ChrisTorng/pymss-studio-linux), the original third-party DEB packaging fork.
- `main` mirrors upstream `pymss-project/pymss-studio` **plus additive packaging files only**; no upstream file is modified, so upstream syncs stay conflict-free.
- Upstream `main` is merged automatically by [`.github/workflows/sync-upstream.yml`](.github/workflows/sync-upstream.yml).
  When upstream publishes a newer `vX.Y.Z` release, that sync dispatches a DEB build that publishes a release automatically.
- Builds run in [`.github/workflows/linux-deb.yml`](.github/workflows/linux-deb.yml): one amd64 DEB on Ubuntu 22.04, then installation smoke tests on Ubuntu 22.04, 24.04 and 26.04.

Downloads, requirements, manual build steps and known limits are documented in [LINUX.md](LINUX.md).

## Scope and honesty statement

- This is **not** an upstream release and is **not** endorsed by the Pymss Studio maintainers.
- Application code, model compatibility and UI belong to upstream. Only Linux packaging, build provenance and WebKitGTK compatibility overlays are added, and they are applied at build time inside CI.
- Licensing stays AGPL-3.0, inherited from upstream.
- Package scope: Ubuntu amd64, online/bootstrap variant (bundled CPython 3.12 and worker sources; Torch environments and models are installed on first use). No ARM64, Flatpak, RPM or AppImage artifacts are produced here.

## Manual build

```bash
gh workflow run linux-deb.yml -f version=0.1.3 -f publish=true
```

Leave `publish` empty to only keep the run artifact, and leave `version` empty to derive it from the nearest upstream-style `vX.Y.Z` tag.
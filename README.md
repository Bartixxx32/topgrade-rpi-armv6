# topgrade-rpi-armv6

[Topgrade](https://github.com/topgrade-rs/topgrade) builds for the original
Raspberry Pi 1 and Pi Zero (armv6l, hard-float), built by GitHub Actions.

Upstream publishes armv7 and aarch64 Linux binaries, but no armv6 build,
and compiling Topgrade on a Pi 1 takes a very long time. This repo
cross-compiles the latest upstream release for
`arm-unknown-linux-gnueabihf` with `-C target-cpu=arm1176jzf-s` and
publishes the binary as a GitHub release. A scheduled workflow checks
weekly for a new upstream version.

## Install on the Pi

```sh
curl -fsSL -o topgrade https://github.com/Bartixxx32/topgrade-rpi-armv6/releases/latest/download/topgrade-armv6
chmod +x topgrade
sudo install -m 0755 topgrade /usr/local/bin/topgrade
topgrade --version
```

Verify the download against `topgrade-armv6.sha256` from the same release:

```sh
curl -fsSL -O https://github.com/Bartixxx32/topgrade-rpi-armv6/releases/latest/download/topgrade-armv6.sha256
sha256sum -c topgrade-armv6.sha256
```

Note: the sha256 file expects the binary to be named `topgrade-armv6`
in the current directory.

## Important: disable self-update

This is an unofficial armv6 build. Topgrade's built-in self-update would
replace it with an upstream binary (armv7/aarch64), which will not run on
a Pi 1 / Zero (it segfaults). Before the first run, add to
`~/.config/topgrade.toml`:

```toml
[misc]
no_self_update = true
disable = ["restarts", "firmware", "tailscale"]
```

Update by downloading a newer release from this repository instead.

## Notes

- Target: Raspberry Pi 1 Model B/B+ and Pi Zero, Raspbian/Raspberry Pi OS
  (armhf). The binary is dynamically linked against glibc.
- Release tags match the upstream Topgrade version (e.g. `v18.0.0`).
- This is an unofficial build. Topgrade itself is GPL-3.0-or-later;
  see the upstream repository for source and license.

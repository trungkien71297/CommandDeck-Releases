# CommandDeck Releases

CommandDeck is a Linux TUI + local HTTPS server that lets you run pre-declared commands from your phone over the LAN. This repository is the **public download and release-notes** channel; the source code is maintained privately.

## Download

Go to the [Releases](../../releases/latest) page and download the archive matching your Linux system:

| Your system | Download |
| --- | --- |
| Most desktops/laptops (Arch, Ubuntu, Debian, Fedora, openSUSE, Mint…) — x86_64, glibc | `commanddeck-<version>-linux-x64-glibc.tar.gz` |
| Alpine Linux x86_64 (musl) | `commanddeck-<version>-linux-x64-musl.tar.gz` |
| Linux ARM64 with glibc (Raspberry Pi OS 64-bit, Ubuntu/Debian/Fedora ARM64…) | `commanddeck-<version>-linux-arm64-glibc.tar.gz` |
| Alpine Linux ARM64 (musl) | `commanddeck-<version>-linux-arm64-musl.tar.gz` |

Not sure about libc? Run `ldd --version 2>&1 | head -1`: if it mentions `musl`, choose the `-musl` archive; otherwise choose `glibc`.

Each archive contains the standalone `commanddeck` binary (no Bun/Node.js required), an installer, documentation, and third-party license notices. `SHA256SUMS` is published alongside the archives.

## Install

```bash
tar -xzf commanddeck-0.1.0-linux-x64-glibc.tar.gz
cd commanddeck-0.1.0-linux-x64-glibc
./install.sh            # installs ~/.local/bin/commanddeck (no root needed)
commanddeck
```

Options: `./install.sh --system` installs to `/usr/local/bin`, `./install.sh --prefix DIR` installs to `DIR/bin`, `./install.sh --uninstall` removes the binary while keeping `~/.config/commanddeck`.

See `INSTALL.md` inside the archive (or the release notes) for details.

### Arch Linux (AUR)

```bash
yay -S commanddeck-bin
# or
paru -S commanddeck-bin
```

## Requirements

- Linux x86_64 (SSE4.2) or ARM64; glibc 2.17+ for `glibc` builds (kernel 3.2+ on x64, 3.7+ on arm64).
- `openssl` command (required to create the local TLS certificate).
  - Arch: `sudo pacman -S openssl`
  - Debian/Ubuntu: `sudo apt install openssl`
  - Fedora: `sudo dnf install openssl`
  - Alpine: `sudo apk add openssl libstdc++ libgcc`
- Optional: `iproute2` for LAN IP detection, Noctalia for the default launcher command.
- A real terminal; for the pairing QR, a terminal around 73×33 or larger.

## Quick start

```bash
commanddeck
```

First run creates `~/.config/commanddeck/` (config, pairing token, TLS certificate). In the TUI:

- `p` — show the pairing QR for the iOS app; `h` switches LAN interface.
- `v` — manage devices (approve, deny, revoke) and rotate the QR token (`r`).
- `a` / `e` / `d` — add / edit / delete commands; `Enter` runs the selected command locally.
- `Tab` — focus the live log; `Enter` opens output details; `c` clears the log.
- `q` or `Ctrl+C` — quit and stop the server.

The server binds to the selected LAN IP on port `47820` by default (`COMMANDDECK_PORT` overrides). It is intended for LAN use only.

## Updates

Download the new release archive and run `./install.sh` again. Your `~/.config/commanddeck` data is kept. AUR users receive updates through their AUR helper.

See [CHANGELOG.md](CHANGELOG.md) for release notes.

## iOS app

The iOS client is not released yet. When available, download links will be published here (TestFlight/App Store). The minimum compatible CommandDeck Linux version will be listed in the release notes and changelog.

## Security

- Use CommandDeck only inside your local network; do not expose the port to the Internet.
- Treat the pairing QR and token as passwords. Rotate the QR token from Devices (`r`) if it leaks, and revoke lost devices from the same screen.
- Report security vulnerabilities privately as described in [SECURITY.md](SECURITY.md).

## License

CommandDeck binaries are proprietary; see `LICENSE` inside each release archive. Third-party components (including OpenTUI and FFmpeg) are covered by their own licenses, included under `licenses/` in each archive.

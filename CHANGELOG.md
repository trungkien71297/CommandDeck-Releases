# Changelog

## [0.1.0] - 2026-12-17

First public release.

### Added

- Linux TUI + HTTPS server for running pre-declared commands from a phone on the LAN.
- Command management (add, edit, delete, local test-run, `detach` for GUI apps, `confirm` approval for remote runs).
- Interactive-shell commands in a PTY with automatic terminal-window launch for full-screen TUI apps; authorized clients can add commands as argv arrays.
- Pairing QR code with LAN interface selection and TLS certificate fingerprint pinning.
- Per-device tokens with TUI approval, denial, revocation, and pairing-token rotation.
- Live log with output details, scrolling, and clear.
- Rate limiting, concurrent-run limit, duplicate-run protection, approval timeout.
- Standalone Linux builds: x86_64 (glibc/musl) and ARM64 (glibc/musl), plus installer.
- Arch Linux AUR package: `commanddeck-bin`.
- iOS client implementation guide (app not yet released).

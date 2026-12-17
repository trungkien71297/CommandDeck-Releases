# Security Policy

## Supported versions

| Version | Supported |
| --- | --- |
| 0.1.x | Yes |

## Reporting a vulnerability

Please do **not** open a public issue for security vulnerabilities.

Use GitHub's private vulnerability reporting (Security → Advisories → Report a vulnerability) on the source repository, or contact the maintainer privately through GitHub (`@trungkien71297`). Include:

- Affected version and platform (distro, architecture, libc).
- Steps to reproduce or proof of concept.
- Impact and any suggested mitigation.

Please allow time for a fix and release before public disclosure.

## Security model notes

- CommandDeck is designed for trusted local networks (LAN) only. Do not expose the HTTPS port to the public Internet.
- The pairing token inside the QR and per-device tokens are bearer credentials. Anyone who obtains a valid token can act as that client until the token is rotated or the device is revoked.
- CommandDeck never accepts command strings or argv from clients; clients only send command ids that already exist in the local config.
- Remote execution of commands marked `confirm: true` requires explicit approval on the Linux TUI.
- TLS certificate fingerprints in the QR protect official clients against man-in-the-middle attacks; they are not a substitute for keeping tokens secret.

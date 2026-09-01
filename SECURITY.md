# Security

## Reporting a vulnerability

Please report it privately: **[Report a vulnerability](../../security/advisories/new)** (the Security
tab → Advisories). The report is visible only to the maintainer until an advisory is published, and
it needs no email address from either of us. Do not open a public issue for a vulnerability.

Useful to include: what you found and why it matters, the steps to reproduce it, and the PorteroBar
version (the commit is printed at the top of `~/Library/Logs/PorteroBar/portero.log`) plus your macOS
version.

Expect an acknowledgement within a week. There is no bug bounty — this is a personal project given
away for free.

## Supported versions

Only the current `latest` release is fixed. The app updates itself, so the answer to almost anything
is to be on the newest build.

## What PorteroBar deliberately exposes

It opens doors. That is the product, and it shapes what counts as a vulnerability.

- **Anyone with the Mac unlocked in front of them can open the street door**, from the menu bar,
  without re-authenticating. That is the whole point of the app, exactly like the entry phone on the
  wall. Lock your Mac.
- **Armed auto-open** opens the next call by itself for a window you choose, up to four hours. Also
  the point, also deliberate.
- The Fermax account's credentials live in a `0600` JSON file under
  `~/Library/Application Support/PorteroBar/secrets/`, **not in the Keychain and not encrypted** —
  the README explains why. Anyone who can already read your home folder as you can read them. That
  trade-off is documented, not accidental.

What *is* in scope:

- opening a door without the user asking, or a stale notification, URL or panel being able to open
  one — a door that opens itself is the worst bug this app can have
- the credentials, the room JWT or the FCM token leaving the machine, or reaching the log
- anything in the live-video `WKWebView` that can navigate away from its bundled page, run injected
  script, or reach the filesystem
- accepting a push, a call registry entry or a signalling message from a source that is not Fermax,
  or acting on one for someone else's intercom
- the auto-updater installing a DMG that does not match the `sha256` in the release notes

## What it talks to

Fermax's cloud (`*.fermax.io`) and Google's push service, both over TLS, plus this repository for
updates. There is no server belonging to this project, no telemetry, and no analytics.

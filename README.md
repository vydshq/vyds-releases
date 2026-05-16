# vyds releases

Public release artifacts for the [vyds](https://vyds.io) desktop app.

This repo holds signed and notarized binaries plus the auto-update manifest. The source code lives in a separate private repo.

## Install

Grab the latest installer from the [Releases](https://github.com/vydshq/vyds-releases/releases) page.

**macOS (Apple Silicon):** download `vyds_<version>_aarch64.dmg`, open it, and drag vyds to Applications.

The app is signed by Developer ID Application: vyds LLC and notarized by Apple, so Gatekeeper opens it cleanly.

## Auto-update

Future updates install automatically in the background. The app reads `latest.json` from this repo's latest release on startup and applies any newer signed build it finds.

## Issues

Please report bugs through the in-app help menu or by visiting [vyds.io](https://vyds.io).

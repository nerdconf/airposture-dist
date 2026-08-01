# AirPosture Distribution

Public distribution channel for AirPosture releases and automated update
metadata.

This repository intentionally contains no application source code. The private
source repository is `nerdconf/airposture`.

## Release contract

- Releases use semantic-version tags such as `v0.1.1`.
- Each published release contains exactly these artifacts:
  - `AirPosture-<version>-macos-arm64.dmg`
  - `AirPosture-<version>-macos-arm64.dmg.sha256`
  - `AirPosture-<version>-macos-arm64.zip`
  - `AirPosture-<version>-macos-arm64.zip.sha256`
  - `AirPosture-<version>-macos-arm64.zip.edsig`
- The DMG is the customer installer. The ZIP is the Sparkle update payload.
- Both builds come from the same signed and notarized app bundle.
- The `.edsig` contains only Sparkle's public signature output. The private
  update-signing key never leaves the release Mac.
- Sparkle reads the append-only update feed at
  <https://www.airposture.app/appcast.xml>. Its enclosure URLs point here.
- Release notes state the minimum supported macOS version and user-visible
  changes.
- Do not publish drafts, debug builds, signing credentials, source archives,
  or private customer information.

## Current state

Version `0.1.1` will be the first public build. Its release remains a draft
until the DMG, ZIP, checksums and Sparkle signature have all been verified.

Product support: [hey@nerdconf.com](mailto:hey@nerdconf.com)

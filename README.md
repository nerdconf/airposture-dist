# AirPosture Distribution

Public distribution channel for AirPosture releases and automated update
metadata.

This repository intentionally contains no application source code. The private
source repository is `nerdconf/airposture`.

## Release contract

- Releases use semantic-version tags such as `v0.1.0`.
- Customer builds are attached to GitHub Releases as
  `AirPosture-<version>.zip`.
- Every customer build must be signed and notarized before publishing.
- Release notes must include the minimum supported macOS version and the
  SHA-256 checksum of the ZIP.
- Automated update metadata or an appcast will live in this repository once
  the updater used by the app is finalized.
- Do not publish debug builds, signing credentials, source archives, or private
  customer information here.

## Current state

The distribution channel is ready, but no customer-ready build has been
published yet.

Product support: [hey@nerdconf.com](mailto:hey@nerdconf.com)

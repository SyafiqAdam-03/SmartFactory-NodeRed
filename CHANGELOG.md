# Changelog

All notable changes to this repository are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.0] - 2026-12-06

First tagged release. Exported from the live IRIV PiControl and imported
unchanged apart from one redaction.

### Added

- `flows.json` — the deployed flow: the **Smart Factory Input** tab (five
  inject buttons, four function nodes, one HTTP request, one debug node) plus
  the original Cytron demo tab, kept for reference.
- `.gitattributes` forcing LF line endings, so the JSON and any scripts stay
  valid when the repo is cloned on Windows and copied back to the device.

### Security

- The Wi-Fi hotspot password in the Cytron demo tab is replaced with
  `CHANGE-ME`. **The device itself was not modified** — change the hotspot
  password on the IRIV separately.
- `flows_cred.json` is git-ignored and was never committed.

### Known issues

- The placeholder `change-this-key` appears in four function nodes and must
  match `NODERED_API_KEY` in the backend `.env`.
- Random batch numbers derive from the last digits of `Date.now()` and wrap
  roughly every 28 hours, so they are not sequential.
- The Node-RED editor has no login configured.

[Unreleased]: https://github.com/SyafiqAdam-03/smart-factory-nodered/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/SyafiqAdam-03/smart-factory-nodered/releases/tag/v1.0.0

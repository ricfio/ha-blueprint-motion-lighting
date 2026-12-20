# Changelog

All notable changes to this project will be documented in this file.

The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project follows
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- Nothing yet.

## [0.2.0] - 2026-12-20

### Added

- Configurable handling of managed lights changing to `on` or `off`: remove the changed light from the cycle or cancel the entire cycle. Changes by users and other automations are treated alike.
- Optional timer helper to expose the remaining turn-off countdown.

### Fixed

- Motion sensors in `unknown` or `unavailable` state no longer keep the no-motion timer active.
- Cancelling the entire cycle no longer turns off the other managed lights.

## [0.1.0] - 2026-11-14

### Added

- Initial release of the Motion Lighting Home Assistant blueprint.
- Motion-based light activation using one or more binary sensors.
- Support for multiple target lights.
- Optional lux-based activation control.
- Configurable no-motion turn-off delay.
- Optional turn-on transition and brightness control.
- Optional turn-off transition control.
- Manual light-off cancellation.
- Optional debug logging.
- English documentation and Home Assistant import instructions.

[Unreleased]: https://github.com/ricfio/ha-blueprint-motion-lighting/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/ricfio/ha-blueprint-motion-lighting/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/ricfio/ha-blueprint-motion-lighting/releases/tag/v0.1.0

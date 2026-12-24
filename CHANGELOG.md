# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [1.1.2] - 2026-12-24

### Security

- Runtime dependency `ws` updated to 8.23.4 (GHSA-37g9-w4hg-h9qr: memory exhaustion through unbounded automatic pong replies).

## [1.1.1] - 2026-11-16

### Fixed

- Stops could not be added from the Discovery screen: Gladys refused their text feature, which had no `min` / `max` ("t_device_feature.min cannot be null"). It now declares `min` / `max` 0, as Gladys requires for a feature without a range.

## [1.1.0] - 2026-10-26

### Changed

- Requires Gladys 5.3.0 or later: the manifest declares search keywords and
  the countries where the integration works, for the new catalog of Gladys
  5.3. Listed under the **Transport & mobility** catalog category.
- Integration SDK 0.16.

## [1.0.2] - 2026-10-22

### Security

- The image is rebuilt on the latest `node:24-alpine` (Node.js and Alpine
  security patches); development tools and CI actions up to date.

## [1.0.1] - 2026-10-14

### Changed

- The integration moved to the `gboulvin/Gladys-LeTEC` repository: its image is
  now `ghcr.io/gboulvin/gladys-letec`.

## [1.0.0] - 2026-10-14

### Added

- First version of the TEC integration: next departures of the buses, the
  Liège tram and the Charleroi metro of Wallonia, from the TEC timetable (open
  data, CC0) corrected by the real-time feed of the Belgian Mobility open data
  portal (delays, cancellations, skipped stops).
- One device per monitored stop, with an optional line filter: next departure,
  next bus (line, destination, time, delay), delay, following departure, list
  of the next departures and number of disruptions.
- Scene triggers: departure soon (1 to 30 minutes before), departure delayed,
  departure cancelled, new disruption.
- Scene actions: get the next departure of a stop, check whether a line is
  disrupted.
- Dashboard widgets: departure board of a stop, disruptions of your lines.
- Configuration-screen actions: search for a stop by name, stops near the
  houses of Gladys, connection test, timetable update.
- Works without an API key (real-time every 20 minutes, within the anonymous
  quota); a free key refreshes it every minute. The cloud badge says when the
  real-time data is degraded.
- Texts, manifest and documentation in English, French, German and Spanish.

[Unreleased]: https://github.com/gboulvin/Gladys-LeTEC/compare/v1.1.2...HEAD
[1.1.2]: https://github.com/gboulvin/Gladys-LeTEC/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/gboulvin/Gladys-LeTEC/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/gboulvin/Gladys-LeTEC/compare/v1.0.2...v1.1.0
[1.0.2]: https://github.com/gboulvin/Gladys-LeTEC/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/gboulvin/Gladys-LeTEC/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/gboulvin/Gladys-LeTEC/releases/tag/v1.0.0

# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.4] - 2026-12-08

### Changed

- Trademark notice for Lightwave (no logo: none found on the official site)

## [0.1.3] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.2] - 2026-10-26

### Changed

- Integration SDK 0.16 (no change for the devices).

## [0.1.1] - 2026-10-26

### Added

- The Lightwave public API with the API token and the refresh token of the
  "API" page of my.lightwaverf.com (as lightwave2's `LWLink2Public`): the
  bearer token kept in memory and renewed before its end; the new refresh
  token Lightwave gives at each renewal kept in the Gladys configuration by
  the integration itself (never in `/data`, never in the logs).
- The hierarchy (homes and devices) once an hour, the feature values every
  60 s (30 to 300): lights and dimmers (on/off, brightness), sockets and
  relays (on/off), radiator valves and thermostats (temperature, target
  temperature, mode off/heating, heating state), window and movement
  sensors, battery, power in watts. The hub, three-way relays, LEDs and
  buttons are not shown.
- Heating commands off by default (`allow_heating`), target temperature
  bounded to 5 °C and a configurable ceiling (25 °C, 40 at most). Mode "off"
  and 5 °C are protective: not held back by the option, a pause or the queue,
  available right after a restart, checked by a read and sent again while
  contradicted (the guide lists when they can fail).
- A command a read contradicts is said in the status; reads after commands
  grouped; 500 devices and 10 read requests per cycle at most; stale values
  never published again; an API refusing fresh bearer tokens stops without
  spending refresh tokens; an unexpected answer of the token endpoint no
  longer counts as refused tokens; a refusal met by a protective command
  is kept like one met by a read (review r2); a bearer token the API has
  accepted once is renewed on a 401; heating ids bound to the account and
  never wiped by an empty answer; beyond 1 500 features the reads rotate.
- After new tokens, the heating ids are checked against the homes of the
  account (a new token of the same account turns off at once); a device
  skipped by the rotation keeps its badge (review r3).
- Commands serialized per device within Gladys' 5 s and read again after;
  401/403/429/5xx handling with persisted stops and pauses; badges; the
  "Test the connection" button; docs en/fr; cover.

[Unreleased]: https://github.com/LM1LC3N7/gladys-lightwave/compare/v0.1.4...HEAD
[0.1.4]: https://github.com/LM1LC3N7/gladys-lightwave/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-lightwave/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-lightwave/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-lightwave/releases/tag/v0.1.1

# Change Log

All notable changes to this project will be documented in this file. This project adheres to [Semantic Versioning](http://semver.org/) and [Keep a CHANGELOG](http://keepachangelog.com/).

## [unreleased] - unreleased

### Fixed


### Added


### Changed

- Update to work with ponyc 0.79.0 ([PR #93](https://github.com/ponylang/livery/pull/93))

## [0.16.0] - 2026-11-06

### Changed

- Update to work with ponyc 0.78.0 ([PR #84](https://github.com/ponylang/livery/pull/84))

## [0.15.0] - 2026-10-17

### Changed

- Update to work with pony 0.77.0 ([PR #83](https://github.com/ponylang/livery/pull/83))

## [0.14.0] - 2026-09-30

### Changed

- Update to work with pony 0.74.0 ([PR #81](https://github.com/ponylang/livery/pull/81))

## [0.13.0] - 2026-09-27

### Changed

- Update to work with ponyc 0.73.0 ([PR #80](https://github.com/ponylang/livery/pull/80))

## [0.12.0] - 2026-09-13

### Changed

- Update to work with ponyc 0.72.1 ([PR #79](https://github.com/ponylang/livery/pull/79))

## [0.11.0] - 2026-09-11

### Changed

- Update to work with ponyc 0.72.0

## [0.10.0] - 2026-09-07

### Changed

- Require ponyc 0.71.0 or later ([PR #77](https://github.com/ponylang/livery/pull/77))

## [0.9.0] - 2026-09-04

### Changed

- Update to work with ponyc 0.70.0 ([PR #75](https://github.com/ponylang/livery/pull/75))

## [0.8.0] - 2026-08-21

### Changed

- Update to work with Pony 0.69.1 ([PR #73](https://github.com/ponylang/livery/pull/73))
- Require ponyc 0.69.1 or later ([PR #73](https://github.com/ponylang/livery/pull/73))

## [0.7.0] - 2026-08-07

### Fixed

- Fix connections losing data when closed under backpressure ([PR #63](https://github.com/ponylang/livery/pull/63))
- Fix connections hanging on close during message handling ([PR #63](https://github.com/ponylang/livery/pull/63))
- Fix connections stalling under sustained write load ([PR #63](https://github.com/ponylang/livery/pull/63))
- Fix SSL/TLS connection bugs ([PR #63](https://github.com/ponylang/livery/pull/63))
- Fix a macOS bug where connecting could close an unrelated connection ([PR #63](https://github.com/ponylang/livery/pull/63))
- Fix missing TLS close_notify on connection close ([PR #63](https://github.com/ponylang/livery/pull/63))

### Changed

- Require ponyc 0.67.0 or later ([PR #63](https://github.com/ponylang/livery/pull/63))

## [0.5.0] - 2026-06-30

### Fixed

- Fix connections closed mid-transfer by the idle timeout ([PR #58](https://github.com/ponylang/livery/pull/58))

### Changed

- Drop support for Windows 10 ([PR #58](https://github.com/ponylang/livery/pull/58))

## [0.4.0] - 2026-06-27

### Fixed

- Fix compilation against ponyc 0.65.0 ([PR #54](https://github.com/ponylang/livery/pull/54))
- Fix connections going silent or truncating output under load ([PR #56](https://github.com/ponylang/livery/pull/56))

## [0.3.0] - 2026-05-28

### Changed

- Require ponyc 0.64.0 or later ([PR #51](https://github.com/ponylang/livery/pull/51))

## [0.2.0] - 2026-04-12

### Fixed

- Fix potential connection hang when timer event subscription fails ([PR #44](https://github.com/ponylang/livery/pull/44))

### Changed

- Require ponyc 0.63.1 or later ([PR #44](https://github.com/ponylang/livery/pull/44))

## [0.1.4] - 2026-04-07

### Fixed

- Fix connection stall after large message with backpressure ([PR #42](https://github.com/ponylang/livery/pull/42))

## [0.1.3] - 2026-03-28

### Fixed

- Fix crash when a WebSocket connection is disposed before initialization completes ([PR #39](https://github.com/ponylang/livery/pull/39))

## [0.1.2] - 2026-03-24

### Changed

- Update hobby dependency to 0.4.0 ([PR #36](https://github.com/ponylang/livery/pull/36))

## [0.1.1] - 2026-03-22

### Fixed

- Fix WebSocket connections hanging on shutdown when client disconnects ([PR #35](https://github.com/ponylang/livery/pull/35))
- Fix idle timeout firing prematurely on TLS WebSocket connections ([PR #35](https://github.com/ponylang/livery/pull/35))

## [0.1.0] - 2026-03-14

### Added

- Initial release


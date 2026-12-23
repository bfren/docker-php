# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [4.0.10] - 2026-12-23

### Changed

- Base image updated to `bfren/alpine` [4.1.4](https://github.com/bfren/docker-alpine/blob/v4.1.4/CHANGELOG.md),
  which includes `tzdata`, so `bf tz` no longer needs network access. `bf tz clean` is removed.

## [4.0.9] - 2026-12-21

### Changed

- PHP 8.3, 8.4 and 8.5 move from Alpine 3.24 to 3.25, which has the PHP releases below. PHP 8.2 stays on Alpine 3.22.
- Base image updated to `bfren/alpine` [4.1.2](https://github.com/bfren/docker-alpine/blob/v4.1.2/CHANGELOG.md),
  which updates Nushell to 0.118.0 - your own Nushell scripts may need changes.

### Security

- PHP updated to [8.3.38](https://www.php.net/ChangeLog-8.php#8.3.38),
  [8.4.29](https://www.php.net/ChangeLog-8.php#8.4.29) and [8.5.14](https://www.php.net/ChangeLog-8.php#8.5.14), which
  each fix 15 vulnerabilities.
- The PHP 8.2 images still have PHP 8.2.35, without the 12 security fixes in 8.2.36 or the 15 in 8.2.37 - when this
  version was released, Alpine 3.22 had neither. Use PHP 8.3 or later to get them. PHP 8.2 security support ends on
  2026-12-31.

## [4.0.8] - 2026-12-16

### Security

- Base image updated to `bfren/alpine` [4.1.1](https://github.com/bfren/docker-alpine/blob/v4.1.1/CHANGELOG.md),
  which fixes a use-after-free in BusyBox `awk` (CVE-2026-38753). Each PHP version stays on the same Alpine version as
  before.

## [4.0.7] - 2026-12-05

### Changed

- Base image updated to `bfren/alpine` [4.1.0](https://github.com/bfren/docker-alpine/blob/v4.1.0/CHANGELOG.md). Each
  PHP version stays on the same Alpine version as before.

## [4.0.6] - 2026-12-03

### Fixed

- Base image updated to `bfren/alpine` [4.0.5](https://github.com/bfren/docker-alpine/blob/v4.0.5/CHANGELOG.md). The
  4.0.5 images for PHP 8.2 to 8.5 have Alpine's own BusyBox instead of the bfren build, so `envdir` and other applets
  are missing and `bf env load` fails - including in images built on them.

## [4.0.5] - 2026-12-03

### Changed

- Base image updated to `bfren/alpine` [4.0.4](https://github.com/bfren/docker-alpine/blob/v4.0.4/CHANGELOG.md),
  which adds `bf pkg install --fallback-revision` and `bf pkg installed`.

## [4.0.4] - 2026-11-25

### Changed

- Base image updated to `bfren/alpine` 4.0.3, which rebuilds BusyBox, figlet and Nushell without changing their
  versions - see the [Alpine changelog](https://github.com/bfren/docker-alpine/blob/main/CHANGELOG.md).

### Fixed

- README: the "Building on this image" Dockerfile was missing the `BF_IMAGE` and `BF_VERSION` build arguments,
  so `bf-install` failed when you followed it.
- README: the `docker run` example now uses the Quay.io image, like the rest of the examples.

## [4.0.3] - 2026-11-20

### Changed

- PHP updated to 8.3.37, 8.4.28 and 8.5.13.

## [4.0.2] - 2026-11-10

### Changed

- Base image updated to `bfren/alpine` 4.0.2, which updates Nushell to 0.117.0 - your own Nushell scripts may need
  changes - see the [Alpine changelog](https://github.com/bfren/docker-alpine/blob/main/CHANGELOG.md).

## [4.0.1] - 2026-11-06

### Changed

- Base image updated to `bfren/alpine` 4.0.1, which moves to Alpine 3.22.8 and 3.24.4 (with security fixes) and
  rebuilds BusyBox, figlet and Nushell - see the
  [Alpine changelog](https://github.com/bfren/docker-alpine/blob/main/CHANGELOG.md).

## [4.0.0] - 2026-11-05

### Changed

- **Breaking:** base image updated to `bfren/alpine` 4.0.0 - see the
  [Alpine changelog](https://github.com/bfren/docker-alpine/blob/main/CHANGELOG.md).
  `bf env set` must now run as root.
- Images are built and published by the shared `bfren/docker` build workflow (`build.yml`), replacing the separate
  `dev.yml` and `publish.yml` workflows.

[4.0.10]: https://github.com/bfren/docker-php/compare/v4.0.9...v4.0.10
[4.0.9]: https://github.com/bfren/docker-php/compare/v4.0.8...v4.0.9
[4.0.8]: https://github.com/bfren/docker-php/compare/v4.0.7...v4.0.8
[4.0.7]: https://github.com/bfren/docker-php/compare/v4.0.6...v4.0.7
[4.0.6]: https://github.com/bfren/docker-php/compare/v4.0.5...v4.0.6
[4.0.5]: https://github.com/bfren/docker-php/compare/v4.0.4...v4.0.5
[4.0.4]: https://github.com/bfren/docker-php/compare/v4.0.3...v4.0.4
[4.0.3]: https://github.com/bfren/docker-php/compare/v4.0.2...v4.0.3
[4.0.2]: https://github.com/bfren/docker-php/compare/v4.0.1...v4.0.2
[4.0.1]: https://github.com/bfren/docker-php/compare/v4.0.0...v4.0.1
[4.0.0]: https://github.com/bfren/docker-php/compare/v3.2.1...v4.0.0

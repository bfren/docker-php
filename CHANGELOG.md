# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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

[4.0.5]: https://github.com/bfren/docker-php/compare/v4.0.4...v4.0.5
[4.0.4]: https://github.com/bfren/docker-php/compare/v4.0.3...v4.0.4
[4.0.3]: https://github.com/bfren/docker-php/compare/v4.0.2...v4.0.3
[4.0.2]: https://github.com/bfren/docker-php/compare/v4.0.1...v4.0.2
[4.0.1]: https://github.com/bfren/docker-php/compare/v4.0.0...v4.0.1
[4.0.0]: https://github.com/bfren/docker-php/compare/v3.2.1...v4.0.0

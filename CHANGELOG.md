# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.0.0] - 2026-12-15

### Changed

- Composer package renamed from `humanmade/hm-rewrite` to `beapi/hm-rewrite`.
  Projects must update their `require` entry.
- `beapi/hm-rewrite` replaces `humanmade/hm-rewrite`, so both cannot be
  installed side by side when another dependency still requires the upstream package.

## [1.3.0] - 2026-12-15

### Added

- Composer 2 support: `composer/installers` now accepts `^1.0 || ^2.0`.
- This changelog.

### Changed

- Synchronized the fork with upstream [humanmade/hm-rewrite](https://github.com/humanmade/hm-rewrite) 1.2.0.

## [1.2.0] - upstream

### Added

- Integration layer with the Rewrite Rule Testing plugin.

## [1.1.0] - upstream

### Changed

- License identifier corrected to `GPL-2.0-or-later`.

### Removed

- Back-compat code not compatible with PHP 8.

## [1.0.0] - upstream

- Initial tagged release.

[2.0.0]: https://github.com/BeAPI/hm-rewrite/compare/1.3.0...2.0.0
[1.3.0]: https://github.com/BeAPI/hm-rewrite/compare/1.2.0...1.3.0
[1.2.0]: https://github.com/BeAPI/hm-rewrite/compare/1.1.0...1.2.0
[1.1.0]: https://github.com/BeAPI/hm-rewrite/compare/1.0.0...1.1.0
[1.0.0]: https://github.com/BeAPI/hm-rewrite/releases/tag/1.0.0

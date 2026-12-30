# Changelog

## [1.1.4] - 2026-12-30

### Changed

- Use Bun for dependency management, builds and tests.
- Replace Husky and lint-staged with Lefthook.

### Fixed

- Reuse the same line ID when both inputs end with a line containing only `__proto__` without a trailing newline.

## [1.1.3] - 2026-01-26

### Added

- API references.
- package.json `packageManager` field.

### Changed

- Migrate from Jest to vitest.
- Migrate from Travis CI to GitHub Actions.
- Upgrade packages.

### Removed

- `@types/node` dependency.

## [1.1.2] - 2025-08-26

### Changed

- Tweak readme.

## [1.1.1] - 2025-08-26

### Changed

- Upgrade packages.

## [1.1.0] - 2024-09-05

### Changed

- Tweak build process.
- Upgrade packages.

## [1.0.8] - 2020-11-17

### Added

- Lint script.
- Node.js 12 support.

### Changed

- Make `diff_linesToChars` and `diff_charsToLines` public.
- Upgrade packages.

## [1.0.7] - 2020-06-02

### Changed

- Upgrade packages.

## [1.0.6] - 2019-12-17

### Changed

- Upgrade packages.

## [1.0.5] - 2019-12-17

### Added

- CHANGELOG.md file.

## [1.0.4] - 2019-07-22

### Changed

- Upgrade packages.

## [1.0.3] - 2019-07-22

### Changed

- Move `__test__` to `tests` folder.
- Upgrade packages.

## [1.0.2] - 2019-06-03

### Changed

- Upgrade packages.

## [1.0.1] - 2019-03-01

### Added

- Installation and documentation to readme.

### Fixed

- Fix the definitions of public members.

## [1.0.0] - 2019-03-01

### Added

- TypeScript port of [google/diff-match-patch](https://github.com/google/diff-match-patch).
- Full test coverage with all tests passed.

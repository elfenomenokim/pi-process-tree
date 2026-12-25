# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses `MAJOR.MINOR.PATCH`.

## [0.1.2] - 2026-12-26

### Fixed

- With a locale such as `de_DE`, `ps` prints `0,0` and translated dates, every row was skipped and
  nothing was tracked, with no error. `ps` now runs with the C locale.
- TypeScript projects made by `tsc --init` got two type errors from inside the library.

### Changed

- The READMEs are shorter and say what 3-second sampling can miss. Exports, options, limits and
  other tools moved to `docs/reference.md` and `docs/ko/reference.md`.

## [0.1.1] - 2026-12-24

### Fixed

- `stop()` now reaches SIGKILL when the program ends within the grace period. The timer did not keep the
  program alive, so a child that ignores SIGTERM stayed behind. The exit now waits until the signalled
  processes are gone, at most `killGraceMs`, and then sends the SIGKILL to those that are still the same.
  A program whose children end at once is not held up.

## [0.1.0] - 2026-11-20

### Added

- Initial release: `process-tree.ts` with ps parsing, (pid, start time)
  identity tracking, the CPU hog rule, SIGTERM/SIGKILL escalation and
  `guardWorkerChild`.
- `killGraceMs` option for the SIGTERM to SIGKILL wait in `stop()`.
- Suite (`tests/process-tree.test.mjs`), demo (`docs/demo/track.mjs`) and
  lifecycle diagrams (`docs/diagrams/track.mmd`, `track.ko.mmd`).
- English and Korean READMEs, AGENTS.md and community files.

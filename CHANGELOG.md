# Changelog

All notable changes to this content pack. Versions follow [semver](https://semver.org); the pack
version is bumped whenever any package inside it changes.

## 1.3.0 — 2026-08-01

- Manifest migrated from the legacy `metadata.json` to `coach.json` schema v1
  (`integrity`, `engines`, `audience`, `features`, `include`/`exclude`, `preview`, `provides`).
- `@ameksike/quiz/politics-global` **1.1.0** — replaced the multimedia demo placeholder with 22 real
  Global Geopolitics questions, full EN/ES parity (same ids, same order); session settings tightened
  to `limit: 10`, `quota: 7`, 15-minute timer.
- `@ameksike/course/driving-b` **2.0.1** — twelve real units (readings, a video and an assessment
  pointing at the geopolitics quiz).
- `@ameksike/theme/dark-driving` **1.0.0** — new dark theme package.

## 1.0.0 — 2026-07-01

- Initial pack with a placeholder quiz and an empty course folder.

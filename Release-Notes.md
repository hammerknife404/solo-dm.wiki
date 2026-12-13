# Release Notes

Every full release, newest first. Download the zip from the release's page.
This page is generated from the GitHub releases; do not edit it here.

## [v5.0.3](https://github.com/hammerknife404/solo-dm/releases/tag/v5.0.3) · 2026-12-13

**Merged**

- Wiki Release Notes page, generated on every release ([#8](https://github.com/hammerknife404/solo-dm/pull/8))

[Full diff](https://github.com/hammerknife404/solo-dm/compare/v5.0.2...v5.0.3)

## [v5.0.2](https://github.com/hammerknife404/solo-dm/releases/tag/v5.0.2) · 2026-12-13

**Fixes**

- **Timed effects expire on their own.** Advancing the clock (`/rest`, or time passing in play) now ends every timed effect whose end time has passed, and lists what ended.
- **Removing a whole blind pool works.** `/sudo` treats it as a Class 2 override: the pool's rolls are discarded, never rewritten, and the other pools are untouched.
- **`/sudo revert` skips log-only entries** in the audit trail instead of trying to undo them.
- **Stricter save checks.** `true`/`false` can no longer pass where a number is expected (HP, Hit Dice, death saves, exhaustion, ability scores, resource pools).
- **Dice hint.** The error for a bare `2d20` (no advantage/disadvantage) no longer suggests notation with a stray `+`.
- **Memory record recovery** ignores anything pasted below the `--- HUMAN ANCHOR ---` line when reading the header.

**Under the hood**

- Tests run on every pull request (Python 3.10 and 3.13).

**Merged**

- Add CI workflow (tests on PRs) ([#6](https://github.com/hammerknife404/solo-dm/pull/6))
- Fix engine edge cases: rest expiry, sudo revert/pool removal, bool checks ([#7](https://github.com/hammerknife404/solo-dm/pull/7))

[Full diff](https://github.com/hammerknife404/solo-dm/compare/v5.0.1...v5.0.2)

## [v5.0.1](https://github.com/hammerknife404/solo-dm/releases/tag/v5.0.1) · 2026-12-13

**Merged**

- Add the wiki ([#5](https://github.com/hammerknife404/solo-dm/pull/5))

[Full diff](https://github.com/hammerknife404/solo-dm/compare/v5.0.0...v5.0.1)

## [v5.0.0](https://github.com/hammerknife404/solo-dm/releases/tag/v5.0.0) · 2026-12-13

**Merged**

- Restructure Solo DM Engine skills: shared engine, live file, bug fixes ([#1](https://github.com/hammerknife404/solo-dm/pull/1))
- Add shareable bundle (skills + project in one zip) ([#2](https://github.com/hammerknife404/solo-dm/pull/2))
- Add release workflow ([#3](https://github.com/hammerknife404/solo-dm/pull/3))

[Full diff](https://github.com/hammerknife404/solo-dm/commits/v5.0.0)

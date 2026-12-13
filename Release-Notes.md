# Release Notes

Every full release, newest first. Download the zip from the release's page.
This page is generated from the GitHub releases; do not edit it here.

## [v5.1.0](https://github.com/hammerknife404/solo-dm/releases/tag/v5.1.0) · 2026-12-13

**New**

- **Combat runs the clock.** Each `combat next` moves the in-game clock 6 seconds and expires effects on the way, so a 1-minute spell cast in round 1 ends as round 11 starts. `combat end` reports how long the fight took in-game and prompts `/checkpoint`.
- **Timed effects are linked to what they hold up.** `effect add Bless --for 1m --concentration` or `effect add False Life --for 1h --temp-hp 7`. When the effect expires, is ended (`effect end`), or concentration breaks (failed save, new concentration spell, 0 HP), the concentration and any temp HP it granted go with it. Temp HP from another source is left alone.
- **DM style template.** `DM-STYLE-TEMPLATE.md` (in the zip and the repo) is a starting point for voice, tone, pacing and table rules: paste it into Project instructions on claude.ai, or copy it to `CLAUDE.local.md` in Claude Code.

**Fixes**

- `combat round N` can no longer move to an earlier round (time never runs backwards outside `/sudo`).
- A long rest that clears temp HP also releases the effects that granted it.

**Under the hood**

- Save checks cover the new effect fields (`who`, `concentration`, `temp_hp`, `expires_at`) and allow only one concentration effect per creature.
- MIT license; README rewritten for players.

**Upgrading on claude.ai:** 8 of the 9 skills changed (all but `diceroll`). Re-upload all 9 `.skill` files from the zip so they stay in step. Existing saves load as they are.

**Merged**

- Track timed effects with linked concentration and temp HP ([#9](https://github.com/hammerknife404/solo-dm/pull/9))
- Add MIT license, player-first README and DM style template ([#10](https://github.com/hammerknife404/solo-dm/pull/10))
- Run the clock through combat rounds; prompt /checkpoint at combat end ([#11](https://github.com/hammerknife404/solo-dm/pull/11))
- Add v5.1.0 release highlights ([#12](https://github.com/hammerknife404/solo-dm/pull/12))

[Full diff](https://github.com/hammerknife404/solo-dm/compare/v5.0.3...v5.1.0)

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

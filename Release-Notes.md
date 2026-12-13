# Release Notes

Every full release, newest first. Download the zip from the release's page.
This page is generated from the GitHub releases; do not edit it here.

## [v5.4.0](https://github.com/hammerknife404/solo-dm/releases/tag/v5.4.0) · 2026-12-13

**New**

- **Exhaustion 4 halves your HP maximum.** Reaching level 4 lowers HP above the new maximum, and healing, Hit Dice and level-ups stop there. A long rest lowers exhaustion before restoring HP, so resting from 5 to 4 leaves you at half and from 4 to 3 at full. Dropping below 4 brings the maximum back, but not the HP you lost.
- **HP-maximum drains.** A wight's Life Drain or a vampire's bite: `max-hp reduce 7 --source Life Drain` lowers your maximum until a long rest, and `max-hp clear` ends it early (greater restoration). It works for the sidekick too, and a maximum drained to 0 is death. With exhaustion 4+, the maximum is halved first and the drain comes off after.
- **Three attuned items at most.** A 4th attuned item is refused, and the message names the three you have, so you can choose which to drop.

**Fixes**

- Massive damage (instant death) now compares with your reduced HP maximum, as the rules say.

**Upgrading on claude.ai:** 8 of the 9 skills changed (all but `diceroll`). Replace all of them together, because they share one validator. Existing saves load as they are; a save already at exhaustion 4 with HP above half is corrected the next time its HP changes.

**Merged**

- Effective HP maximum: exhaustion 4+, HP-max drains, attunement limit ([#24](https://github.com/hammerknife404/solo-dm/pull/24))

[Full diff](https://github.com/hammerknife404/solo-dm/compare/v5.3.0...v5.4.0)

## [v5.3.0](https://github.com/hammerknife404/solo-dm/releases/tag/v5.3.0) · 2026-12-13

**New**

- **Max HP follows CON.** Changing CON with `/sudo` now asks which case it is:
  - `--hp recompute` for a real change (a tome, a curse). Max HP moves by the modifier change × your level, and damage you've taken carries over. +1 CON modifier at level 3 is +3 max HP, and the tool does that arithmetic for you.
  - `--hp keep` when the old score was a typo and max HP was already right.

  `revert` undoes either choice, HP included.
- **Per-level HP bonuses.** Dwarven Toughness, Tough and Draconic Resilience go in `hp_bonus_per_level`. Every level-up adds the bonus, and taking Tough later also applies it to the levels you already have.
- **HP check.** `levelup_tool.py hp` shows how your max HP is built from Hit Dice, CON and the bonus. Under fixed HP it must match exactly; under rolled HP it must fall inside the possible range. Every level-up plan runs this check first.
- **Sidekicks use Tasha's.** The Expert, Spellcaster and Warrior classes come from *Tasha's Cauldron of Everything*, the latest official version. It isn't open content, so the engine doesn't include it:
  - Claude Code: put your own copy in `rules-local/sidekicks.md`. That folder is git-ignored and never bundled.
  - claude.ai: add it to Project knowledge as `sidekicks.md`.

  Claude won't build or level a sidekick from memory. `engine/references/sidekicks.md` covers what the engine adds on top of the book: a late joiner catches up one level at a time, your HP method applies, the sidekick makes death saves, and it counts as a party member when sizing fights.

**Fixes**

- Level-ups ignored per-level HP bonuses, so a hill dwarf came up 1 HP short every level. The starter character Hesk now records his Dwarven Toughness.

**Upgrading on claude.ai:** 8 of the 9 skills changed (all but `diceroll`). Replace all of them together, because they share one validator. Existing saves load as they are. If your character has Dwarven Toughness, Tough or Draconic Resilience, record it once; your max HP already includes it, so use `keep`:
`/sudo set character.hp_bonus_per_level --value 1 --create --hp keep`
That covers Hesk too, if you started the starter campaign before this release.

**Merged**

- Sidekicks: read Tasha's from a local, git-ignored copy ([#18](https://github.com/hammerknife404/solo-dm/pull/18))
- HP follows CON: per-level bonus, sudo --hp, and an HP check ([#19](https://github.com/hammerknife404/solo-dm/pull/19))
- Add v5.3.0 release highlights ([#20](https://github.com/hammerknife404/solo-dm/pull/20))

[Full diff](https://github.com/hammerknife404/solo-dm/compare/v5.2.0...v5.3.0)

## [v5.2.0](https://github.com/hammerknife404/solo-dm/releases/tag/v5.2.0) · 2026-12-13

**New**

- **The SRD 5.1 ships with the engine.** No more finding and adding it yourself. Claude Code reads it from `srd/`; on claude.ai, add the 3 files in `claude-ai/srd/` to your Project knowledge. Level-ups now read class tables from these files.
- **Starter campaign.** *Coldwater Delve*, with Hesk Ironvow, a level 1 hill dwarf Life cleric built from the SRD. Say "start the starter campaign": Claude still asks how you want to level and checks the content boundaries, then opens with the hook. On claude.ai, add the 4 files in `claude-ai/starter/` to the Project first.
- **Take the lower temp HP pool when you want it.** SRD 5.1 lets you keep your temp HP or take the new grant. `temp 4 --swap` (or `effect add ... --temp-hp 4 --swap`) takes the new one even when it's lower. The default still keeps the higher pool, and the tool now tells you `--swap` exists.

**Fixes**

- SRD tables cleaned up: the Druid and Rogue class tables and the weapons table are whole again. Layout only, no wording changed.

**Under the hood**

- `LICENSE` says `srd/` is CC-BY 4.0 (with the WotC attribution), not MIT.

**Upgrading on claude.ai:** 3 skills changed since v5.1.0 (`importcharacter`, `levelup`, `state`). If you're coming from v5.0.x or earlier, replace all 9. Then add the 3 SRD files to each campaign's Project (they can replace an SRD PDF you added before). Existing saves load as they are.

**Merged**

- Ship the SRD 5.1 text in srd/ ([#13](https://github.com/hammerknife404/solo-dm/pull/13))
- Add a ready-to-play starter campaign ([#14](https://github.com/hammerknife404/solo-dm/pull/14))
- Let the player keep a lower temp HP pool (SRD 5.1) ([#15](https://github.com/hammerknife404/solo-dm/pull/15))
- SRD: fix broken class/weapon tables, stale release notes, license scope ([#16](https://github.com/hammerknife404/solo-dm/pull/16))
- Add v5.2.0 release highlights ([#17](https://github.com/hammerknife404/solo-dm/pull/17))

[Full diff](https://github.com/hammerknife404/solo-dm/compare/v5.1.0...v5.2.0)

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

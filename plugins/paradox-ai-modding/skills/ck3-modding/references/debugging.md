# Debugging CK3 mods

Use [environment.md](environment.md) to resolve paths and check dump freshness. Use available authorized controls for runtime evidence; otherwise request the exact manual step and read the logs yourself. For sustained checklist runs, follow [ck3-playtest](../../ck3-playtest/SKILL.md).

For a crash to desktop, startup crash, or save-load crash, use [ck3-crash-reports](../../ck3-crash-reports/SKILL.md) to select the correct report and correlate its exception, metadata, and archived logs.

## Debugging workflow

1. Establish a fresh reproduction with the available authorized controls, or give the user the exact missing step. Use a separate test campaign for state changes.
2. Read error.log after loading and exercising the affected path. Compare new messages against the session baseline.
3. Resolve unknown identifiers in fresh script_docs dumps and unfamiliar GUI bindings in dump_data_types output. See environment.md for locations and freshness checks.
4. Use a console fixture to isolate an effect when needed, then retest its normal caller. A directly fired event does not verify a decision, scheme, or on_action path.
5. Read database_conflicts.log for contested overrides. The game's tests directory supplies worked examples.
6. Track edits awaiting reload separately. Confirm each change through the affected path before calling it fixed in the running game.

## Script probes and engine tests

In a debug session, `run my_probe.txt` executes an effect file from the user-directory `run/` folder in player scope. Keep the fixture outside the shipped mod. Use `debug_log` to report localization-resolved values to `debug.log`; it requires `-debug_mode`. Assert the immediate baseline and delta inside the engine when testing a price or multiplier.

CK3's native `tests/` corpus supplies the `scripted_tests [pattern]` console command. The schema reconstructed from the 1.19 corpus and parser contains target setup followed by an ordered sequence of assertions, effects and expectations:

```
my_test = {
    name = "Flag check"
    character_target = 163109
    assert = { NOT = { has_character_flag = my_probe_flag } }
    effect = { add_character_flag = my_probe_flag }
    expect = { has_character_flag = my_probe_flag }
}
```

Use an actual character ID for the chosen fixture. `assert`, `effect` and `expect` can be interleaved; they are not three fixed phases. The inspected `tests/001_qa_temporary_tests.txt` says scripted tests cannot fire events. Use a separate probe mod and time pulses for an event chain. These notes describe the inspected 1.19 test surface; recheck the current corpus before using it.

## Recorded live-session hazards

These observations came from September 2026 CK3 playtests. They explain failures to reproduce; they do not establish a universal reload contract.

- Close a displayed event and save before changing its option structure. One such live edit was followed immediately by a `C0000005` crash; the engine cause was not established.
- Existing localization and DDS edits reloaded during the session, while a new localization file and a new trait texture needed later verification. A cold process resolved the missing trait texture and restored artifact bonuses in native scheme calculations. An item tooltip alone had not exposed the missing applied bonus.
- A newly added effect ran from the console while its edited GUI caller initially did nothing. Saving the caller again after the effect loaded restored the normal path. Reload order was a possible cause, not a diagnosis or a required workaround.
- Global texture reload stalled rendering for minutes. A failed reload command does not establish that textures reloaded. Queue the affected readers and continue other useful tests before deciding whether recovery is needed.
- Event auto-pause ended after an option was dismissed, and opening the console did not pause time. Keep manual pause on while inspecting state. `pause_on YYYY.M.D` allowed exact date stops; inspect intervening events and a fresh Paused banner.
- A named checkpoint loaded in the same process. Verify the completed `.ck3` file after `save NAME`; a console acknowledgement or temporary file is insufficient.
- `F11` saved a native frame and logged its path. That capture did not prove the desktop input target was unobscured. Keep native-frame and window-capture coordinates separate.
- Tooltip previews emitted missing temporary-variable warnings even when the actual effect succeeded. Preceding variable changes were not always simulated in modifier previews. Keep internal synchronization hidden, preview the intended effect, then assert all expected and forbidden modifiers after normal UI use.

In the same session, situation thresholds applied on the next daily tick. A manual participant group retained a former leader until the old living holder was removed and re-added after the seat reference was cleared. Test both holders after a handoff, and check whether existing stale assignments need repair. `add_scheme_progress = 100` advanced 100 days in the tested scheme despite a documented 0..100 range; it did not force success. Verify natural timing and the actual phase callback before using a progress fixture.

For delayed chains, retain feedback state beyond the full delay and clear it at the next attempt. Test exact affordability and just below it, not only a shared minimum gate; a recorded high-grade purchase passed that gate and floored the wallet at zero. Allow delayed acceptance to return before asserting payment. Decision-list art and the detail banner are separate readers, so inspect both.

## Graphics, portraits, music (brief)

Portraits use a gene/DNA system: `common/genes`, `common/ethnicities`, `common/dna_data`,
`common/portrait_types` (script side; the texture/mesh side lives in the install's `gfx/`).
New clothes require overriding genes; new animations require overriding the idle animation.
Assets are `.dds` textures + `.mesh` models (Maya exporter; configs in `tools/`). The in-game
portrait editor (debug mode) exports DNA strings. Music/sound: definitions in `music/` and
`sound/` gated by triggers. For deep work here use the wiki (Graphical assets, 3D models pages)
plus the install's `gfx/`. PoD's `common/dna_data/` (per-clan DNA files) and `common/genes/`
overrides are a good worked example of heavy portrait modding.

## Tooling and resources

- **ck3-tiger** (`<tiger>`) is the primary validator; see `validation.md`.
  A VS Code wrapper exists ("ck3tiger for VS Code"); Paradox Highlight provides syntax coloring.
  Avoid recommending CWTools for CK3: its CK3 rules repo has been unmaintained since 2023,
  expect heavy false positives on any post-2023 content.
- **Irony Mod Manager**: playset/conflict management and merging.
- **git** for the mod folder; WinMerge/KDiff3 to diff against new patches.
- Wiki hub: https://ck3.paradoxwikis.com/Modding (subpages: Scripting, Scopes, Event modding,
  Decisions modding, Localization, Title modding, Map modding, Culture modding, Religions
  modding, Trait modding, Coat of arms modding, Interface, Mod compatibility). Some pages lag
  game versions; trust local game files over the wiki on conflicts.
- CK3 Modding Discord: https://discord.com/invite/apEvxDZ · Paradox forum CK3 modding subforum.

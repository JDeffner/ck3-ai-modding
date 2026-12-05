# Evidence and limits

Research date: 2026-10-01. This package preserves the useful findings from the Crozier compatch research and related source inspection. It does not distribute vanilla files, DDS payloads, or game dumps.

## Source roles

- `OLD_GAME` means the archived data folder labelled `1.19.0.6`. The label is known; a matching archived executable was not verified.
- `TARGET_GAME` means the installed `game/` directory whose sibling launcher metadata reported `1.20.0.2 (Crozier)`.
- `TARGET_DOCS` means a dump generated from that target, or a retained snapshot with that provenance. The inspected Toolkit changelog records a no-mod Crozier dump refresh.

All game paths in the skill are relative to these roots. Resolve local paths from the mod project or its knowledge bundle. Do not assume another user's directory layout.

## Primary source map

| Finding | Source |
|---|---|
| Old faith nesting and inheritance | `OLD_GAME/common/religion/religion_types/00_christianity.txt` |
| Religion structure | `TARGET_GAME/common/religion/religion_types/_religion_types.info` |
| Faith structure and effective main-rite rules | `TARGET_GAME/common/religion/faith_types/_faith_types.info` |
| Faith examples retaining tenets beside `main_rite` | `TARGET_GAME/common/religion/faith_types/00_faith_types.txt` |
| Rite structure, existence, and doctrine precedence | `TARGET_GAME/common/religion/rite_types/_rite_types.info` and `00_rite_types.txt` |
| Tenet database and field scopes | `TARGET_GAME/common/religion/tenet_types/_tenet_types.info` and `00_tenet_types.txt`; compare old `doctrine_types/30_core_tenets.txt` |
| Character, county, and dated faith assignments | `TARGET_GAME/history/_characters.info`, `_provinces.info`, and `faiths/_faith_history.info` |
| Event override priority | Old and target `events/_events.info` |
| New script names | `TARGET_DOCS/effects.log`, `triggers.log`, and `on_actions.log` |
| Relic templates and eligibility | Paths listed in [events and other changes](events-and-other-changes.md) |
| By God Alone identity | `TARGET_GAME/dlc/dlc030_ce3/dlc030.dlc` |

## Retained audit records

Joel's JDevOS bundle retains `projects/ck3-compatch-redesign.md` and `assets/ck3-compatch-redesign/`. The latter contains `evidence.json`, `mask-audit.json`, `mask-audit.py`, `record-evidence.py`, and `compatch-design.html`. These are optional provenance artifacts; the migration instructions and their limits are included in this skill so it works without that bundle.

The original research inspected a `compatch-architecture.html` proposal for the Toolkit recipe SDK, questions, previews and reviewed contributions. Its prototype checks exercised UI state, not a real mod conversion or game compatibility. This is historical evidence: pxtk 0.2.1 later released catalog, route discovery and migration previews. Read the [current tool contract](../../ck3-modding/references/pxtk.md); that release does not retroactively turn the original research into a runtime migration test.

The retained mask selection, counts, transitions, counterexamples, and payload limits are distilled in [portrait masks](portrait-masks.md). The original inventory includes a 1.18 comparison; do not confuse that with the requested 1.19-to-1.20 transition.

## Evidence states

| State | What the research supports |
|---|---|
| Source-confirmed | Database split, target schema contracts, event priority documentation, script identifiers, current relic source, target launcher version |
| Measured asset evidence | Header inventory and selected retained-payload comparisons; no universal mask converter or complete DDS structural audit |
| Author decision required | Faith versus rite identity, parent choice, reference meaning, holy-site roles, supported save behavior |
| Runtime open | Effective doctrine/tenet inheritance, white-texture cause and repair, event load/hot-reload behavior, relic creation and eligibility, complete mod compatibility |

Recheck relevant source files when the target version changes. Do not extrapolate these findings to all 1.20 patches, to later releases, or to unrelated texture consumers without evidence.

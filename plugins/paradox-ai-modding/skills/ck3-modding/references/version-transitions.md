# Moving a mod between CK3 versions

Use three inputs: the old vanilla data, the new vanilla data, and the mod that was built against the old data. The target is the new game with the mod's intended behavior preserved. A file that merges without conflicts is only a candidate result.

For the specific 1.19.0.6 to 1.20.0.2 transition, use [CK3 Update to Crozier](../../ck3-update-to-crozier/SKILL.md) alongside this workflow. It records the faith/rite split, portrait-mask audit, documented event priorities, and the limits of the research.

## Establish the inputs

1. Read the project's paths and check the actual directories. Record the full version when the files or validator expose it, rather than only the major/minor label supplied with a folder. Keep user-supplied labels separate from verified build numbers.
2. Record which installation resources exist. `game/` alone is a data snapshot, not a complete runnable installation. Keep the executable and sibling `jomini/` and `clausewitz/` resources from the matching installation. Their presence does not establish a universal database override order.
3. Keep the game directories read-only during analysis. Create an original mod, an editable practice copy, and a separately derived reference result. Never edit the only known-good mod to create a test case.
4. Record hashes for every vanilla file used in the fixture. Include added and removed paths, not only files present on both sides. Keep these provenance records with the local fixture.
5. Check repository branches and existing changes before editing the tool or mod. Do not create commits merely because a test fixture uses Git. If commits are not authorized, a staged index can provide a working-tree diff; explain that this is an index baseline and not committed history.

Treat each data root as a snapshot with known provenance. A folder name, a descriptor's `supported_version`, or an old log is not proof that an executable and data directory belong to the same build.

## Compare the transition before choosing a fixture

Start with text categories that can affect the requested mechanics: `common`, `events`, `gui`, localization, and relevant data bindings. Count unchanged, changed, added, and removed files separately. Compare normalized text when line endings or BOMs would otherwise obscure changes, but retain the original bytes for provenance and encoding checks.

An apparent removal needs a search in the new data. Search for the former definition ID and a distinctive part of its body, then read the new folder's `_*.info` file. Check these possibilities before calling the content deleted:

- A folder or file was renamed.
- A database was split into separate types.
- A property moved into a nested block.
- The same object is now defined in another file.
- A helper, trigger, or scope changed while its callers kept similar text.
- An old event window or data binding was replaced.

Do not infer a universal rename from one matching line. Check definitions, callers, and the new schema. Do not globally replace `scope:activity` with `involved_activity`: a saved activity scope and the character's current activity are different contracts.

## Build a useful migration fixture

Choose a playable feature with a cost, benefit, duration or cooldown, entry point, and visible feedback. Trace every state writer to its readers. A patron modifier used by a decision, an activity discount, and an event option is a coherent feature. Unrelated broken identifiers added solely to raise an error count are not.

Use authentic old-version syntax and real upstream changes. Include several distinct cases where the mechanic permits them:

| Case | What it tests |
|---|---|
| Both game and mod change the same cooldown or reward | A visible conflict and an explicit design decision |
| Game changes another part of a modified activity | A clean merge that preserves both sets of changes |
| A database moves to a new directory | Missing-path review and manual relocation |
| A trigger or scope changes | Semantic validation after the text merge |
| Upstream fixes an unrelated event in a fully overridden file | Preservation of upstream fixes outside the mod's custom event |
| Custom decision, modifier, and localization remain unchanged | Valid additive content is not reported as a conflict |

Use the old game's required override mechanism. If that version requires a full event-file replacement, a one-event file is not an equivalent old-version fixture. Conversely, do not assume a future single-event override property or priority convention from an announcement or a previous synthetic test. Verify it in the target schema and engine before using it in a playable mod.

A legacy full-file mod is a useful stress test, but it carries unchanged upstream content and can surface its existing diagnostics. Explain that cost. Do not broaden a new production mod solely to make the test harder.

For a small teaching workspace, copy only the relevant vanilla files into labelled old/new snapshot directories, byte-for-byte. State that they are focused snapshots. Run the same scanner against the complete supplied roots at least once before claiming the focused fixture covers the relevant work.

Keep a reference implementation independent of the merge result: start with the new vanilla files and reapply the intended mod changes. If the reference is merely the automatic merge output, comparing the two does not test correctness.

## Work through the compatch

For each changed file or definition:

1. Compare old vanilla with the mod. Write down the mod's intentional changes.
2. Compare old vanilla with new vanilla. Identify upstream fixes, new requirements, and removed contracts.
3. Preview the three-way merge. Confirm which side is old vanilla, new vanilla, and the editable mod.
4. Apply a clean merge only after inspecting it. Resolve overlapping changes as a gameplay decision. Choosing the new game's cooldown is not automatically correct if the mod deliberately changes event frequency.
5. For a moved database, rebase on the new file and schema, reapply the mod behavior, create the correct destination, and remove the obsolete mod path. A rename alone does not convert old fields to a new schema.
6. Save, run structural and semantic validation, then inspect the Git diff. Update `supported_version` after the script work is complete; changing it does not establish compatibility.
7. Record review decisions and their evidence. If source files change later, reopen the review rather than trusting a stale result.

Event IDs and file paths are different identities. A file list and an event list can describe the same work. Their counts must not be added and presented as independent defects. Localization identity also includes language; equal key names in different languages are not a conflict.

File-path comparison does not find every dependency. Mod-only files can call removed triggers, refer to deleted definitions, or use old GUI bindings without sharing a path with vanilla. Scan and validate these files even when the compatch list is empty. An empty list is not a compatibility certificate.

## Validate with the correct Tiger

Tiger's version number is its own release number. Read the release body or startup output for its supported CK3 version. In the inspected releases, Tiger 1.17.0 targets CK3 1.18.3, while Tiger 1.18.0 and 1.19.0 target CK3 1.19.0. Those are examples, not a rule for choosing future versions.

Keep separate validators when comparing game versions. Do not replace the user's installed validator as a side effect of obtaining an older one. Pass the game directory explicitly; otherwise a successful run can silently validate against the wrong installation.

Run this matrix and retain the raw output:

| Mod | Data and validator | Purpose |
|---|---|---|
| Original mod | Old version | Establish old-version validity and inherited findings |
| Original mod | New version | Demonstrate actual incompatibilities |
| Reference or updated mod | New version | Verify that migration findings are resolved |
| Unmodified source fixture or vanilla | Matching version | Distinguish upstream findings from authored changes |

Inspect the JSON reports. A process exit code of zero can coexist with reported errors. Count `severity` values and read locations, confidence, and the full scope chain. A `removed` report may put the version in its message and the offending trigger in its location; a summary of messages alone loses the cause.

Do not subtract diagnostics only by line number: inserting one option shifts every later event. Compare diagnostic key, message, source path, offending statement, and relevant caller chain. Keep counts separate from semantic findings; weak scope reports may vary with traversal and scope propagation. Matching-version vanilla can already contain duplicate fields or questionable saved scopes.

Unmodified full-file copies can be treated differently from modified definitions by the validator. A copied block that is now classified as mod content can receive localization checks that were suppressed for vanilla. If a baseline run does not reproduce a finding, inspect the exact unchanged block and key in both source trees before calling it mod-introduced. Do not hide the discrepancy behind a global suppression.

For an English-only fixture, explicitly validate English and say so. Do not treat missing translations in other languages as migration defects. At the same time, ensure every custom decision title, description, tooltip, confirmation, modifier label, and option label is present.

When only the new `game/` data is available, a separate validation wrapper can point to that data and to existing engine layers. Label it as mixed-layer static validation. It cannot validate new engine bindings, new executable behavior, or the completeness of the target installation. Never present this as a game launch or silently replace the installed data to satisfy the validator.

## Verify writers and the editor entry point

Test the actual commands through a VS Code extension host, in a disposable copy of the mod. Pure merge tests do not cover editor buffers, encodings, source selection, or saves.

Check these outcomes:

- Selecting an event in a large file opens the relevant event, not line one.
- A comparison opens the expected old or new source on the left and the real editable mod on the right.
- A conflict preview includes all three source roles and leaves disk and dirty editor contents unchanged.
- A clean merge preserves custom mechanics, carries upstream fixes, and equals the independent reference modulo permitted line-ending differences.
- Applying one event update preserves other events, namespaces, and helpers in the same mod file.
- Changed source files or dirty buffers cannot cause an old scan to overwrite current work.
- Relocation creates a populated destination and removes only the intended obsolete file.
- The saved result has exactly one UTF-8 BOM where required, not zero or two. New files can use the editor's platform line endings; verify those separately from content.
- Source hashes remain unchanged. Git shows only the intended mod edits.
- Saved reviews reopen when their source fingerprint changes.

VS Code can hide a disk BOM from `TextDocument.getText()` and restore it during save. Do not blindly prepend a BOM to both the text and an editor already configured for `utf8bom`. A filesystem byte check is necessary.

A newly created file edited through `WorkspaceEdit` can remain unsaved without an ordinary visible editor. Open its document and explicitly check `save()` before checking its contents on disk. A successful edit call does not prove that a populated file was saved.

Normalize generated text consistently. Inserting LF-only fragments into a CRLF vanilla file creates mixed endings. A three-way merge may correctly normalize those endings while differing byte-for-byte from a poorly formed reference. Establish the encoding and newline policy at the generator's output boundary; preserve raw vanilla snapshots separately.

## Make the review screen useful

Show source roles where they remain visible while scrolling. Keep full paths available in tooltips or another stable location. Use short text states such as “Game changes only,” “Game and mod changed,” and “Missing at old path: review.” Do not use “deleted” when the scanner only established the absence of an exact path match.

Explain the unit of work. A whole-file replacement and its individual events are alternate views of the same source changes. Explain that a clean merge still needs validation and that custom-only references are outside a path-comparison list.

Check the rendered screen at a practical window size. Confirm that users can identify both sources, locate the selected event, find preview/apply actions, and return to Source Control. API assertions verify behavior, not visual legibility. If the screenshot connection is unavailable, state exactly which visual checks remain open.

## Finish with a live-engine check

Do this after the static and editor work. Use the executable and complete data from the target version. Swapping only `game/` under an older executable can produce a misleading result; first confirm the executable's build and retain a recoverable original installation.

Register a separate test mod and use a disposable save or new campaign. Do not overwrite the user's normal playset or saves. Exercise the actual decision or activity entry point, not only a console-fired event that may lack travel, host, guest, or activity scopes.

For a funded-pilgrimage mechanic, verify the decision cost, ten-year state, discounted activity cost, separate route/option costs, charitable option gates, gold deduction, piety and stress effects, expiration, and cooldown. Check invalid cases such as insufficient gold and absent patronage. Verify holy-site bonuses through a faith that actually controls the relevant site. Read fresh logs and confirm the winning overrides.

Keep runtime status separate from static status. “Reference generated,” “validator checked,” “editor workflow checked,” “visually inspected,” and “played in the target engine” are different claims.

## Evidence for the 1.18 to 1.19 example

The following changes were observed directly in supplied CK3 1.18.4 and 1.19 data. Recheck them against the exact build before applying them elsewhere.

| Evidence | Migration implication |
|---|---|
| `common/religion/holy_sites/00_holy_sites.txt` becomes `common/religion/holy_site_types/00_holy_site_types.txt` | Move to the target database and rebase its content |
| Jerusalem's `flag = jerusalem_conversion_bonus` becomes a `parameters` block in the new holy-site file | Renaming the directory alone is insufficient |
| `common/activities/activity_types/pilgrimage.txt` changes `has_house_power_parameter` to `has_house_aspiration_parameter` | Carry the trigger migration into overridden activity code |
| That activity removes `root.` from several `pilgrimage_base_cost` uses | Preserve the target activity's scope contract |
| `pilgrimage.2005` changes cooldown from two to five years and adds eligibility checks in both selection stages | Resolve mod frequency deliberately and keep both new guest guards |
| `pilgrimage.1130` changes a second `limit` to `alternative_limit` | Do not restore the old duplicate block after merging |
| `pilgrimage.3302`, `.3303`, and `.3401` replace selected saved activity scopes with `involved_activity` | Read the full caller and option before transferring a scope fix |
| New pilgrimage events add `dynasty = none`, update animations, and add a rain-storm widget | A full-file mod must carry unrelated upstream changes too |

The local Pilgrim Hospices fixture uses these changes without inventing a future engine property. Its original and reference sources remain local; no vanilla corpus is redistributed with this skill.

## Static observations from CK3 1.21 (Florin)

The following changes were observed directly in an installed CK3 1.21 data tree (static inspection only; not a full playtested migration guide). Verify against the target installation's `_*.info` schemas and live playtesting before migrating a mod:

- **New `common/` databases**: `districts/`, `roads/` (`road_types/`, `road_modifiers/`), `title_types/`, `trade/` (`trade_good_types/`, `trade_good_categories/`, `trade_market_toll_levels/`, `county_potential_trade_goods/`), `trade_tasks/`, `trade_goods_graphics/`, `holding_sprawl_graphics/`, `holding_sprawl_patterns/`, `holy_orders/`, `puppets/` (`actions/`, `types/`), `religion/` additions (`doctrine_category_types/`, `rite_icons/`, `rite_names/`), `confederation_aspirations/`, `morpheme_strip_rules/`, and `spiritual_fulfillment/`.
- **Building localization keys**: vanilla `localization/english/buildings_l_english.yml` uses bare building IDs (`castle_01:`, `castle_01_desc:`, `castle_02:`) instead of the older `building_<key>` prefix.
- **Dynasty perk modifier spelling**: `common/dynasty_perks/_dynasty_perks.info` and vanilla perks use `faith_character_modifier` rather than legacy `doctrine_character_modifier`.
- **Map dimensions**: vanilla `map_data/provinces.png` is `9216 x 4608` and `heightmap.heightmap` declares `original_heightmap_size = { 18432 9216 }`.
- **Validator status**: `ck3-tiger` 1.19.0 warns against CK3 1.21 data; check for a 1.21-compatible release before treating new-database diagnostics as mod errors.

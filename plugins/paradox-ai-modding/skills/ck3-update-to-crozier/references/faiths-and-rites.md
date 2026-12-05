# Faiths and rites

Source comparison: archived data labelled 1.19.0.6 and installed 1.20.0.2, checked 2026-10-01. The structural findings are confirmed in source. Their effective gameplay behavior has not been tested by this research.

## Database changes

| Old location or structure | Target structure and migration consequence |
|---|---|
| Faiths nested in a religion's `faiths` block under `common/religion/religion_types/` | Faith definitions live in `common/religion/faith_types/`. Give each faith the correct parent through `faith_details.religion`; moving the block alone is insufficient. |
| Religion fields such as `family` at the outer level | Read `religion_types/_religion_types.info`; identity and presentation fields now include a `religion_details` block. Keep remaining religion-level behavior in its documented location. |
| Faith identity and presentation at the old faith's outer level | Read `faith_types/_faith_types.info`; `faith_details` contains religion, color, icons, heads, graphics, and the documented government override. Other fields remain outside it. |
| Core tenets defined in `doctrine_types/30_core_tenets.txt` | Target definitions live in `tenet_types/`, with a distinct schema. Custom tenet bodies and their callers need review, not just relocation. |
| Repeated faith `doctrine` entries, including tenets | Target faiths and rites have separate `tenets` and `doctrines` lists. Classify by actual target definitions, not an ID prefix alone. |
| An old community represented only as a faith | It can remain a faith or become a rite under a selected faith. This is a gameplay choice, not a syntactic rename. |
| Old holy-site assignments | Target faiths separate `holy_sites` and `eminent_holy_sites`. Decide which sites retain global effects. Do not list a site in both. |

Read the target `_*.info` files for each touched database. This table identifies migration boundaries and does not replace their schema.

## Choose the representation

For each old faith, record its old ID, intended community, target faith ID, target rite ID if any, parent, supported bookmarks, and reference intent. Keep IDs stable when their meaning stays stable. Detect collisions with vanilla, dependencies, and other converted definitions before writing.

An independent faith can use a dynamically created main rite or an explicitly scripted one. Target faith documentation states that faith tenets and doctrines seed the dynamic main rite when there is no scripted main rite. A scripted rite with no parent faith is not automatically generated from history; the rite schema documents creation and bookmark-specific parent handling. Do not assume that every declared rite exists at every start date.

Converting a community into a rite needs an explicit target parent faith. Similar names, a shared religion, or current vanilla grouping do not establish the mod author's intended hierarchy. A submod may inherit its parent faith from a dependency. Keep that dependency read-only and record the tested version.

## Preserve effective religion data

Before splitting a definition, resolve what the old faith inherited from its religion. Account for doctrines, tenets, virtues and sins, reserved names, holy sites, heads, graphical defaults, localization, and holy-order fallback data. Preserve the inheritance where the target supports it instead of duplicating every value.

The target documentation establishes these rules:

- A scripted main rite supplies the faith's effective core tenets. Put those tenets on that rite.
- Rite doctrines take precedence in matching doctrine groups. Faith doctrines can fill groups not already filled by the rite or parent religion. Do not move every faith doctrine to the rite or discard every faith doctrine.
- Faith-wide doctrine choices belong on the faith; rite-specific choices belong on the rite.
- DLC-dependent `tenet_selection_pair` data and fallback tenets need to survive the conversion where the chosen schema permits them.

There is a source inconsistency to retain as a test case: some shipped faiths, including `akom_pagan` in `faith_types/00_faith_types.txt`, specify both `main_rite` and faith-level tenets. The documentation says the scripted main rite wins. This is not evidence that automated deletion of every duplicate-looking field is safe. Build a small target-engine case that checks the resulting tenets and doctrines before applying such a cleanup across a mod.

Ordinary holy sites provide local ruler/county modifiers; eminent sites also provide global bonuses according to the faith schema. Religion-level site limits and `main_holy_site` are documented in `religion_types/_religion_types.info`. Assigning every old site to the ordinary list can silently remove intended global benefits.

## Migrate history with the definitions

| History surface | Target contract |
|---|---|
| `history/_characters.info` | `rite` assigns a rite. `faith` selects that faith's mainline rite. `religion = <faith>` remains a documented compatibility form. Do not report every surviving `religion` field as a broken reference. |
| `history/_provinces.info` | For mapped county-capital history, a specified rite takes priority. The docs recommend both faith and rite so the game can fall back to the faith's mainline rite when the selected rite is unavailable in a bookmark. |
| `history/faiths/_faith_history.info` | Faith history can change `main_rite` by date. Preserve the mapping for every supported bookmark rather than hardcoding one current main rite. |
| Rite setup inside faith history | Tenet setup replaces the core set. Doctrine setup replaces specified groups. Preserve DLC variants and their documented fallback order. Rites accumulate chronologically unless moved to another faith. |

Trace religious-head titles, character faiths/rites, county assignments, and dated rite creation together. A correct definition with mismatched history can still start the campaign in the wrong community.

## Update references by meaning

A reference to an old faith can mean either all members of the new parent faith or only the converted rite. Record that choice at each affected usage. Do not globally replace `faith:old_id` with a rite reference or a parent-faith reference.

Search events, effects, triggers, values, decisions, interactions, history, GUI, localization expressions, scripted helpers, and dependency-facing contracts. Look for direct scope references, comparisons, list builders, conversion effects, and tenet/doctrine checks. Dynamic strings and saved-scope paths are coverage gaps for a simple text scanner.

For custom tenets, read `tenet_types/_tenet_types.info` and the matching vanilla tenet. The schema uses different root scopes for fields, including a Rite root for `piety_cost` and a Faith root for `can_pick`. Its UI-selection example uses `flag:<tenet_id>` with `selected_tenets`. Old doctrine-selection code cannot be moved unchanged without checking scope and list contracts. Resolve exact effects and triggers from a target `script_docs` dump.

Recheck localization, icon paths, and GUI data types after the new IDs are in place. Keep broader-faith and exact-rite names distinct where the interface exposes both. A parser pass cannot establish that the displayed community or effective doctrine is correct.

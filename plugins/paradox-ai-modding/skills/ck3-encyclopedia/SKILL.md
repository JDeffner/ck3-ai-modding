---
name: ck3-encyclopedia
description: Create, organize, and edit Crusader Kings III encyclopedia entries and game-concept tooltips. Use for concept definitions, aliases, linked reference entries, native encyclopedia navigation, and readable concept localization. For custom interface layouts use ck3-gui.
---

# CK3 Encyclopedia

Build reference entries through CK3's native game concepts and encyclopedia. Keep definitions useful both in the encyclopedia and in the hover tooltips that reuse them.

Read the mod project's instructions, installed game version, and relevant source before editing. Resolve paths through the project or [ck3-modding environment guide](../ck3-modding/references/environment.md). The game installation is read-only. Use [ck3-modding](../ck3-modding/SKILL.md) when entries accompany gameplay changes; use [ck3-gui](../ck3-gui/SKILL.md) when the request changes windows or bindings.

## Native setup, verified source facts

The following patterns were checked in installed CK3 1.20.0.4 (Crozier) on 2026-10-08. Recheck the current installation when porting them. These are source findings, not a new live-game acceptance test.

| Source under `game/` | What to inspect |
|---|---|
| `common/game_concepts/00_game_concepts.txt` | Concept identifiers, aliases, parents, textures, visibility |
| `localization/english/game_concepts_l_english.yml` | Display names, descriptions, alias wording, concept links |
| `localization/english/gui/encyclopedia_l_english.yml` | Native page names, heading search, generated entry bodies |
| `gui/jomini/encyclopedia/jomini_encyclopedia.gui` | Native navigation, search, entry title/body/image bindings |
| `gui/preload/textformatting.gui` | Actual formatting names and link styles |

### Register the concept

Add a project-prefixed file in `common/game_concepts/`. The top-level identifier is the concept key. Localization alone does not register a concept.

```text
mod_example_guide = {}

mod_example_oath = {
    alias = { mod_example_oaths }
    parent = mod_example_guide
    texture = "gfx/interface/icons/icon_opinion.dds"
}
```

- `alias = { ... }` supplies alternative link identifiers, such as plural or possessive forms. Give each used alias its own `game_concept_<alias>` display localization. Keep the description under the canonical concept key unless a specific caller requires another key. Do not assume aliases are extra search keywords.
- `parent = <concept_id>` records a concept relationship. Vanilla uses it for narrower terms such as `direct_vassal` under `vassal`. Do not treat it as a sidebar-category declaration or a substitute for explicit links.
- `texture` is the entry image field, not `icon`. Vanilla also uses `framesize = { width height }` and `frame = n` for texture strips. Omit them for a single image; copy the frame convention from the actual strip.
- `shown_in_encyclopedia = no` is used by vanilla for concepts that should not be listed. It is not a character-knowledge gate. Check both listing and tooltip behavior when changing it.
- Empty concept blocks are valid vanilla patterns. An image, alias, or parent is not required for every definition.

Check new identifiers and aliases against the mod and vanilla files. Use the project's prefix to avoid taking over another concept. Reuse a suitable existing image when the task does not require new art.

### Add localization and links

Use `localization/<language>/<prefix>_l_<language>.yml`, its matching language header, and UTF-8 with BOM. Preserve the project's script encoding convention. The usual title and body keys are `game_concept_<id>` and `game_concept_<id>_desc`.

```yaml
l_english:
 game_concept_mod_example_guide:0 "Oaths and Service"
 game_concept_mod_example_guide_desc:0 "An oath defines a duty between two characters.\n\n#S Terms#!\n[mod_example_oath|E] describes the duty and its limits."
 game_concept_mod_example_oath:0 "Oath"
 game_concept_mod_example_oaths:0 "Oaths"
 game_concept_mod_example_oath_desc:0 "An oath is a promise of service. Its terms state the duty, its duration, and the consequence of breaking it.\n\nSee [mod_example_guide|E]."
```

This is a registration and formatting example. Replace its wording with the mod's actual rules; it does not add oath mechanics.

- `[mod_example_oath|E]` uses the declared concept and its localized display name. Link aliases in the same way, for example `[mod_example_oaths|E]`.
- Vanilla also uses `[Concept( 'concept_id', 'display text' )|E]` for custom wording. Prefer a localized alias for wording repeated across entries or languages.
- `$game_concept_mod_example_oath$` inserts plain localized text. Use it for a term naming itself in its own definition, avoiding a redundant self-link.
- `|E` is the native `explanation_link` format, defined as light blue in the checked build. `|L` is `game_link`, a different style used for other game links. `#EMP` is italic emphasis, not a linked term or a purple glossary style. Do not recolor global link formats to meet a request for more glossary coverage.
- `\n` and `\n\n` inside the quoted localization string provide line and paragraph breaks. Close formatting with `#!`, for example `#S Terms#!`, `#bold duration#!`, `#weak aside#!`, `#P benefit#!`, or `#N cost#!`.
- A concept's `texture` and an inline `@icon_name!` are different registrations. Copy an existing text-icon use and its definition when adding an inline icon; a DDS filename is not an inline icon identifier.
- Specific trait names can use native trait links, for example `[GetTrait('trait_id').GetName(ROOT.Char)|L]` when the caller supplies `ROOT.Char`. Vanilla uses this pattern with trait-name getters. Use the intended character or `GetNullCharacter` as appropriate. This lets a current trait grade expose its own tooltip without creating duplicate grade concepts. Test the nested hover, not only the displayed name.

## Use native navigation

The native encyclopedia has All Pages and pages such as Game Concepts, Traits, Buildings, Governments, and Schemes. Its GUI obtains these pages from `Encyclopedia.AccessPages`; entries come from `Encyclopedia.GetViewedEntries`. The inspected installation has no `common/encyclopedia` database folder.

Search is documented in native localization as matching entry headings on the current page. Do not promise full-body search, automatic tags, alias indexing, or a new category tab from a concept `parent` field. A title must work as the player's search term.

For a mod reference section, use a plainly named index concept with links to topic concepts, then link back where it helps. Add links from the relevant decision, event, or panel localization so players can reach the index during play. This uses existing navigation without overriding the whole encyclopedia window.

Native category entries may use the corresponding database's name and description. For example, the building body reads `BUILDING.GetDescription` and cost/effect methods; it is not populated by creating a similarly named game concept. Inspect the reader for the surface being changed.

If a distinct category tab or custom browser is explicitly required, inspect current GUI data types and route to ck3-gui. The source bindings above do not prove that the engine exposes a scriptable category registry.

## Write entries players can use

These are editorial recommendations, not engine constraints. Keep the mod's established voice and the user's requested content.

- Start with what the term means. Follow with its practical rule, limit, cost, or player action when that information belongs in the entry.
- Prefer one subject per concept and a few short paragraphs. The inspected native body is 560 units wide, and the same description may appear in a hover tooltip. Split a long guide into linked entries when this improves reading.
- Give index entries a short introduction and useful topic links. Avoid repeating every child description in the index.
- Link the first useful mention of a related concept. Leave ordinary words plain; a paragraph of links is hard to read.
- Use headings for distinct parts and lists for parallel rules. Color concrete benefits and costs, rather than whole paragraphs. Explain a restriction in words as well as color.
- Check facts against implemented behavior and approved design. Distinguish lore, current rules, and future plans. Do not present an unimplemented feature as an available action.
- Keep general definitions independent of a calling character unless the intended surfaces supply that context. Vanilla uses `GetPlayer` in some entries, but an event's `ROOT` or saved scope is not automatically available in encyclopedia browsing.

## Link definitions from live tooltips

Vanilla's `PLAYER_STRESS_TOOLTIP` in `localization/english/gui/ingame_main_l_english.yml` puts `[stress_level|E]` inside its `#T` title, followed by the current level. The body shows active effects, current stress and progress. Follow this pattern when a concept explains a live statistic: `#T [mod_example_oath|E]#!` gives the title its own definition link; it does not require repeating that definition beneath it.

Keep live tooltip bodies focused on the subject's current value, active effects, next threshold, costs and conditions. Put the full rules and background in linked reference entries. When moving a threshold table out of a tooltip, retain those rules in the relevant concepts so the title link provides the removed detail. Do not replace a real cycle or yearly income with an invented monthly rate.

For narrative events, distinguish scene text from choice information. Intrusive scores, probability formulas and loss ledgers can move to option hovers while the scene describes their consequences. Preserve exact odds, costs and already-applied losses through native effect previews or explicit tooltips in the correct character scope. A display-only shared effect can keep a conditional breakdown consistent across several choices without changing their outcomes.

## Verify the affected surfaces

Check declared concepts, parent targets, alias collisions, title/body localization, linked targets, formatting terminators, image paths, and BOMs. Follow [CK3 validation](../ck3-modding/references/validation.md), including relevant localization diagnostics. Fix new diagnostics and report pre-existing ones separately.

Through the actual game entry point, verify the changed concept in the Game Concepts page, search it by its localized heading, and test the link or alias from its intended decision, event, or panel. Read the body and image, follow related links, and check the hover tooltip for clipping or missing context. When an index changes, verify its topic links. Read fresh logs after the reproduction.

Use [ck3-playtest](../ck3-playtest/SKILL.md) for an authorized live session. If the game is unavailable, finish the source work and report the specific listing, search, tooltip, and navigation checks that remain unverified. A validator pass alone does not establish rendered behavior.

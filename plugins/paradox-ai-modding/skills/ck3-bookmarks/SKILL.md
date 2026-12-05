---
name: ck3-bookmarks
description: Create and repair Crusader Kings III bookmarks, starting-character cards, bookmark maps and highlights, saved preview portraits, and weekly challenge entries. Use for wrong titles or arms, shared highlights, missing cards, and failures between New Game, ruler selection, and campaign start.
---

# CK3 Bookmarks

Build bookmarks whose displayed identity, selected historical character, map artwork and actual campaign start agree. Read the project's instructions and use its installed game, mod, log and validator paths. Keep the game and Workshop sources read-only. Install alongside [ck3-modding](../ck3-modding/SKILL.md) for shared scripting and history guidance.

## Establish the contract

Read the installed `common/bookmarks/bookmarks/_bookmarks.info`, `groups/_bookmark_groups.info`, `challenge_characters/_challenge_characters.info`, and the closest character in `bookmarks/00_bookmarks.txt`. Check the game build before copying fields. The schema documents only part of the character record; vanilla entries and native callers supply the rest.

For map, title, portrait or frontend defects, read [native presentation and diagnostic findings](references/presentation.md). For a custom GUI change, also use [ck3-gui](../ck3-gui/SKILL.md). For an archived crash, use [ck3-crash-reports](../ck3-crash-reports/SKILL.md). Do not infer a crash cause from the final log line or a missing decoration.

Separate these four contracts before choosing a fix:

| Contract | Relevant data |
|---|---|
| Card presentation | Name key, title template, government, dynasty, culture, religion/rite, birth, animation, position and saved preview |
| Player selection | `history_id` and `bookmark_type` |
| Geographic presentation | Bookmark background and each character's location texture |
| Campaign state | Dated character/title history, government eligibility, domicile creation and game-start hooks |

`existing_ruler` is the documented default. `history_id` identifies the historical character. The two creation modes, `new_landless_adventurer` and `new_noble_family`, use `title` as their starting location. Do not switch a historical landless ruler into a creation mode to fix its presentation.

## Author or repair

1. Inspect every selectable card, related-character record and weekly entry that uses the affected character. Resolve each identifier against the effective playset. Confirm the historical character is alive at the start date and has the required playable government/title setup when the engine needs it.
2. Keep display metadata accurate. The native title name, rank and arms come from the bookmark title template; they are not a live search for the character's highest office. Use the intended public title. Preserve `history_id` when repairing a label or shield. A text override changes text only, not the title's tier or arms.
3. Distinguish history-time state from post-lobby state. A title granted by a game-start hook does not already exist as a held office in the selection world. Do not move complex startup effects into history merely to change the card. If using an office template granted only after start, test both selection and the resulting ownership. Current source does not establish that every existing-ruler card must hold its displayed title, and it does not prove that every unheld template works.
4. Align the group, date, localization, card positions and artwork. Keep unique bookmark and character name keys. Use matching name, `_desc` and `_subheading` keys where native callers read them. Preserve the project's UTF-8 BOM convention for game data and localization.
5. Export character location overlays separately from the background. Use transparent pixels outside the intended highlight. Changing `title`, `capital` or a card's `position` does not repair an already-authored identical overlay. Shared residences can use distinct display markers connected to the actual geographic anchor; moving the homes is a gameplay decision.
6. Keep saved preview portraits and live history portraits distinct. Inspect `common/bookmark_portraits`, DNA, genes, accessories, portrait modifiers, models and textures before importing a total-conversion portrait. Copy the dependencies required by the selected portrait, within the requested compatibility scope.
7. Update generated weekly/challenge consumers from their source records when the project has them. The installed challenge schema uses the same character structure, but its engine entry point is separate from New Game.

Landless institutional titles and personal domicile titles can belong to one character. Keep their ownership and domicile rules separate. A clerical office's shield is not evidence of a personal residence. Vanilla count-tier landless family titles are a useful setup reference, not permission to invent an ordinary territorial county without a province.

## Verify the actual entry points

Run the project's validator and packaging checks. Inspect exported dimensions, alpha, compression, mip count, naming and per-character differences. Confirm localization and referenced assets exist. Report existing diagnostics separately from new ones.

In a separate campaign, exercise the relevant sequence: New Game, bookmark group, each card's hover and selection, related characters, ruler selection, campaign start and the resulting player/title/government/domicile state. Check the weekly start separately when affected. Preserve existing saves. Read fresh `error.log`, `gui_warnings.log` and `database_conflicts.log` after reproduction.

For startup failures, isolate one boundary at a time in a separate test mod or backed-up diagnostic build: frontend with known-working data, mod history/map with native presentation, then one original character and its dependencies. Retain the character's original date, ID, house, title and group when narrowing the roster. A working menu does not prove the map/history path; a bookmark overview does not prove ruler selection; ruler selection does not prove campaign start or save compatibility.

Finish with the changed behavior, checks actually run, and the specific runtime checks still open. Mark a source preview as a preview. Do not call it an engine pass.

# Bookmark presentation and failure boundaries

Source checked on 2026-10-09 against installed CK3 1.20.0.4 (Crozier), identified by Tiger's game-version detection. Related Realms in Exile runtime work was recorded for 1.20.0.3 on 1 October; it does not certify a later game build. Recheck the installation before relying on these paths or getters.

## Source map

Paths are relative to the effective `game/` or mod root.

| Source | What it establishes |
|---|---|
| `common/bookmarks/bookmarks/_bookmarks.info` | Group/date/default weight, historical ID and the three bookmark types |
| `common/bookmarks/bookmarks/00_bookmarks.txt` | Full cards, related characters, DLC/fallback governments, positions, animations and title text overrides |
| `common/bookmarks/groups/00_bookmark_groups.txt` and `_bookmark_groups.info` | Group definitions and default start dates |
| `common/bookmarks/challenge_characters/_challenge_characters.info` | Challenge entries use the same bookmark-character structure |
| `gui/frontend_bookmarks.gui` | Map overlays, card/related-character rendering and native selection callbacks |
| `gui/shared/coat_of_arms.gui` | Bookmark arms, crown/frame and title-rank readers |
| `localization/english/bookmark/bookmark_l_english.yml` | Native name/title/subheading and biography contexts |
| `common/bookmark_portraits/` | Saved bookmark appearances |
| `history/characters/`, `history/titles/`, `common/landed_titles/` | Actual historical identity, title ownership and domicile eligibility |

### Identity, title and rank

Native `frontend_bookmarks.gui` reads `BookmarkCharacter.GetLandedTitleTemplate.GetCoA` for shields and `BookmarkCharacter.GetTitleName` for title text. Native shared arms use `BookmarkCharacter.GetTier`; bookmark localization also uses `GetTitleTierName`. These readers consume the card's title template. They do not derive the highest office from the later campaign.

Vanilla uses `title_text_override`, for example `WEST_FRANCIA` and `cn_annan`. This is useful for a historical name, but cannot fix the wrong shield or rank. Use the right template when all three need to agree.

Hereward's native record pairs `history_id = 90028` with `title = d_laamp_wake`. `history/titles/01_laamp_titles.txt` assigns that landless office before the 1066 bookmark date. This shows a complete existing-ruler path, with identity and setup in separate databases. Inspect current clergy, adventurer and noble-family examples for the requested kind of start instead of treating all landless characters alike.

Dynasty/house previews are templates, not loaded character dynasties. Native examples check `BookmarkCharacter.HasDynastyTemplate` before dynasty promotion. Provide a branch for a lowborn or omitted template when editing those readers. A guard is a valid data-context correction; it is not proof that an unguarded access caused a reported crash.

### Geographic artwork

The native frontend reads the selected bookmark's background and each selected/hovered character's `GetLocationImage`. Observed asset naming is:

```text
gfx/interface/bookmarks/<bookmark_key>.dds
gfx/interface/bookmarks/<bookmark_key>_<character_name_key>.dds
```

Vanilla and the checked Realms presentation use this pattern. Confirm the effective filenames and getters for the current build. Related characters and custom frontends can have different needs.

The background and location overlay must use the same projection. In the checked vanilla frontend, the full-size selected overlay pulses; the hover overlay has alpha 0.3. The location image therefore needs alpha transparency outside the intended border or marker. An opaque copy of the whole background can redraw unrelated territory and buildings. Unique filenames do not help when their pixels are identical.

Card `position` is UI layout, not a world-map province. A title capital is game state, not an instruction to regenerate a flat bookmark image. Trace the exporter or authored texture before moving any real residence. When several separate homes share a province, distinguish their markers within a local cluster and connect them to the shared anchor, or ask for a gameplay decision to move them.

The checked custom map exports use 1920 x 1080 DXT5 without mipmaps. That is a working project export contract, not a universal engine requirement. Inspect the closest installed texture and validate the actual DDS header, alpha and dimensions for the widget being changed.

### Saved portraits

The card's saved preview and the historical character's live portrait can have separate sources. A total conversion may require custom gene templates and model/accessory definitions for both. Missing saved-preview dependencies can change appearance even when character selection is correct. Do not replace original identities or discard their appearances simply because a dependency-minimal isolation test works.

## Realms in Exile lessons

Evidence: the earlier New Game crash and Character of the Week compatibility work, plus the retained expanded presentation-and-fixes package README and original files. The package depended on an existing Realms installation; it was not a standalone total conversion.

- New Game and Character of the Week followed different engine paths. A working weekly character did not establish that the complete roster or ruler selection worked.
- Removing the two frontend GUI overrides from full Realms did not remove the crash. Realms menus with vanilla data loaded. This separated a usable presentation layer from failures in the full data/asset path.
- The Middle-earth isolation passed bookmarks and ruler selection after restoring province mapping. The Denethor-only version retained its original ID, house, title, bookmark group and date `7033.1.1`; bookmark and ruler selection passed.
- Restoring Denethor's saved preview required 39 custom gene templates plus supporting accessories/models. That was one portrait's dependency set, not a minimum count for other projects.
- The original bookmark GUI remained unchanged. Its group callbacks used `GameSetup.SelectBookmarkGroup( BookmarkGroup.Self )` and `GameSetup.GetBookmarksInGroup( GameSetup.GetSelectedBookmarkGroup )`. Use supported group objects rather than inventing callback arguments.
- The final restored-presentation build passed the bookmark overview. Its final ruler selection, campaign start and save compatibility were not verified. Earlier narrower passes cannot be transferred to that final build.
- The package corrected 243 accessory pattern colormasks with mismatched mip counts and two script compatibility defects. These corrections did not require a bookmark GUI rewrite. Missing dynasty guards remained a possible robustness issue, not the established crash cause; the final package still lacked a campaign-start pass.

Preserve these distinctions when using the prior work as evidence. Texture/model failures may occur during character or history generation; the screen where the crash appears does not identify its subsystem.

# Localization, history, titles/map/CoA, culture, religion, traits, dynasties

## Localization

Folder: `localization/<language>/`; filename **must** end `_l_<language>.yml` (lowercase L, US
spelling "localization"). Encoding: **UTF-8 with BOM** or the file silently fails to load.

```
l_english:                       # first line, must match folder/filename language
 my_key:0 "Some #bold text#! for [ROOT.Char.GetFirstName]"
 other_key: "The :0 version number is optional/deprecated"
```

Format: one leading space, `KEY:0 "value"`. Inside values:

- `$other_key$` — insert another loc key or an engine value (`$VALUE|=+0$`).
- `[Scope.Function]` data functions: `[ROOT.Char.GetName]`, `[GetTitleByKey('k_france').GetName]`,
  `[GetTrait('brave').GetName(GetNullCharacter)]`. Dump all functions with console
  `dump_data_types` → `logs/data_types`.
- Formatting: `#bold ...#!`, `#P` (green), `#N` (red), `#EMP` (italic), combine `#high;bold`.
  Styles defined in `gui/preload/textformatting.gui`.
- Game-concept links: `[faith|E]` (concepts from `common/game_concepts`).
- Icons: `@gold_icon!` (defined in `gui/texticons*.gui`).
- Gendered text via functions, not duplicate keys: `[ROOT.Char.GetSheHe]`, `GetHerHis`,
  `GetLadyLord`; case with `|U`/`|L`. Numbers: `|0`–`|9` decimals, `|=` forced sign, `|%`, `|+`.
- Escapes: `\"` literal quote, `\n` newline.

Overriding a vanilla key errors **unless** the file sits in a replace folder:
`localization/replace/english/` or `localization/english/replace/`. Provide copies for every
language folder (other-language players see raw keys otherwise) — duplicating the English text
into each is standard. Complex conditional text: `common/customizable_localization/`.

Match localization to its caller. `ROOT.Char` worked for recorded character-scoped customizable localization, but blanked a player-owned GUI string in a September 2026 test. `GetPlayer` worked for that panel; event text must retain its event context. `Custom2` uses the called character as root and the second character as `scope:second`.

Literal `[` starts a data function; the recorded 1.19 parser did not accept `\[` as an escape. Use another marker for literal log or UI text. `GetUINameNoTooltip` can render the player as "you"; `GetUINameNotMeNoTooltip` avoids that, while `GetNameNoTooltip` gives a name without the titles added by the UI-name family.

Text-format tags also come from `jomini/gui/jomini/basetextformatting.gui`. Recorded 1.19 resolution was first-definition-wins with explicit `override = yes`, rather than script's last-definition rule. Check both layers before changing a tag.

## History modding

Folder: `history/`. Format (see `history/_history.info`): base key-values, then
`YYYY.MM.DD = { ... }` blocks applied chronologically; values persist until changed.

**Characters** (`history/characters/*.txt`):

```
46706 = {                        # IDs numeric or string
    name = "Saemundr"
    dynasty = 101586             # dynasty vs dynasty_house are DIFFERENT fields
    culture = norse   religion = catholic
    trait = education_learning_3
    father = 46705
    1055.1.1 = { birth = yes }
    1075.6.11 = { add_spouse = 46707 }
    1133.5.22 = { death = yes }  # or death = { death_reason = death_murder killer = X }
}
```

**Titles** (`history/titles/*.txt`): dated `holder = <char id>` (0 destroys, not for
counties/baronies), `liege =` (`0`/omitted = independent), `government =`, `de_jure_liege =`,
`succession_laws = {}`, `change_development_level =`, arbitrary `effect = {}` blocks.

**Provinces** (`history/provinces/*.txt`): per province ID — `culture`, `religion`, `holding`
(e.g. `castle_holding`), buildings, at dates.

**Cultures** (`history/cultures/*.txt`): only `discover_innovation` and `join_era` at dates.

Pitfalls: mixing up `dynasty` vs `dynasty_house` breaks family trees; a title's holder must be
alive at the assignment date; match death dates to title-loss dates or the dynasty tree
mislabels; **re-defining a vanilla character in a new file DUPLICATES them** — edit the whole
vanilla file (same filename) or use `replace_path`.

## Landed titles, map, coat of arms

**Landed titles** (`common/landed_titles/`, schema `_landed_titles.info`). Tiers by prefix:
`b_` barony < `c_` county < `d_` duchy < `k_` kingdom < `e_` empire, plus `h_` hegemony.
Hierarchy is **nested**: county inside duchy, containing ≥1 barony; each barony needs
`province = <map id>`. Ordinary territorial counties and baronies belong to the map.
Higher-tier titles can be titular (`k_x = { color = { 100 255 200 } }`). Native count-tier
landless family titles are a separate pattern, such as `c_nf_yamato`; inspect their domicile
and government rules before adapting them for a historical bookmark. Attributes: `color`, `capital = c_x`, `definite_form`, `landless`,
`de_jure_drift_disabled`, `male_names`/`female_names` (regnal pools), `cultural_names`,
`ai_primary_priority`. Loc: `<title>` + `<title>_adj`. A coat of arms named identically to the
title auto-applies.

**Map** (`map_data/` in the real install): `provinces.png` (unique flat RGB per province,
8/24-bit, NO antialiasing/transparency or CTD), `definition.csv` (`ID;R;G;B;Name;x;` — **IDs must
be sequential or the game crashes**), 16-bit `heightmap.png` (+ repacked `packed_heightmap`),
indexed-palette `rivers.png` (wrong palette = CTD), `adjacencies.csv` (straits). Title/script
modding is easy; map modding is hard and update-fragile.

**Coat of arms** (`common/coat_of_arms/coat_of_arms/`): `pattern =`, `color1..color5` (named
colors from `common/named_colors` or `rgb {}`/`hsv {}`),
`colored_emblem = { texture  color1  instance = { scale position rotation depth } }`, `mask`,
inheritance via `parent =`, quartering via subs. Dynamic CoAs:
`common/coat_of_arms/dynamic_definitions/` (trigger-picked; refresh with
`update_dynamic_coa = yes`). The in-game CoA designer (Royal Court) exports valid script via
"Copy to clipboard". Typos in CoA names fail silently.

## Culture (post-1.5 pillar system — local game files are authoritative; wiki lags)

A culture (`common/culture/cultures/`) references pillars (`culture/pillars/` — one `ethos_*`,
`heritage_*`, `language_*`, `martial_custom_*` each), traditions (`culture/traditions/`), a name
list (`culture/name_lists/`), era progression via innovations (`culture/innovations/`, grouped by
`culture/eras/`), plus `color`, `ethnicities = { 10 = ethnicity_key }`,
`coa_gfx`/`clothing_gfx`/`unit_gfx`. Pillars and traditions carry
`character_modifier`/`culture_modifier`/`province_modifier` + `ai_will_do` — see
`pillars/00_ethos.txt` for the minimal shape.

## Religion

The nested-faith description below applies to pre-Crozier data. In 1.20, use the separate faith and rite databases described in [the Crozier guide](../../ck3-update-to-crozier/references/faiths-and-rites.md). Additional runtime findings for religion mappings, contracts and domicile ownership are in [Crozier runtime notes](crozier-runtime-notes.md).

`common/religion/religion_types/` files define religions containing nested `faiths = { }` blocks.
Religion level: `family` (from `religion_family_types/`), `doctrine =` lines applied to all
faiths, `traits = { virtues = {} sins = {} }`, holy-order names, `custom_faith_icons`.
Faith level: `color`, `icon`, `religious_head = d_x`, repeated `holy_site = key` (sites defined
in `holy_site_types/`, only `county` mandatory), and doctrine/tenet picks (typically 3 tenets
from `doctrine_types/30_core_tenets.txt`). **Faiths cannot be single-object-overridden — whole
file.** Loc: `<key>`, `_adj`, `_adherent`, `_adherent_plural`, `_desc` + deity/term keys
(HighGodName etc.) — copy a vanilla loc file. Icons: 100×100 `.dds` in
`gfx/interface/icons/faith/`.

Doctrines can carry custom **parameters** readable in script (e.g. PoD gates masquerade risk on
`no_masquerade_penalty`); this is the clean way to give faiths/cultures mechanical hooks without
call-site changes — see `mods/pod.md` pattern 11.

## Traits

`common/traits/00_traits.txt`, schema `_traits.info`.
`category = personality|education|childhood|commander|lifestyle|fame|health|court_type`,
skill/stat modifiers, `potential = {}`, `valid_sex`, age bounds. Genetic: `genetic = yes`
(active/inactive inheritance), `inherit_chance`, `birth`, `enables_inbred`; leveled families via
`group_equivalence` (`has_trait = lunatic` matches all levels); portrait hooks
`genetic_constraint_all`, `forced_portrait_age_index`. Loc `trait_<key>` / `trait_<key>_desc`;
icon `gfx/interface/icons/traits/<key>.dds`. Guard dynamic descs with `NOT = { exists = this }`
(per `_traits.info`).

Supernatural/immortal characters: vanilla supports `immortal = yes`, `can_have_children = no`,
`no_prowess_loss_from_age` directly on traits (PoD's vampires ride these; no custom aging system
needed — see `mods/pod.md`). Trait-XP tracks (`has_trait_xp`, `add_trait_xp`) double as
progression ladders (see `mods/agot.md` pattern 5).

Traits have no supported `hidden = yes` field in the recorded 1.19 schema and corpus checks. Use a variable and scripted trigger for an invisible gate. A sex restriction can reject `add_trait`; assert the trait exists before using it as a visual fixture.

## Modifier names

A mod cannot invent a modifier type through `common/modifier_definition_formats/`; that database describes display for engine-defined names. Generated per-scheme families include `<scheme>_scheme_phase_duration_add`, `<scheme>_enemy_scheme_phase_duration_add` and `max_<scheme>_schemes_add`, including custom schemes. A negative phase-duration value makes a scheme faster. The recorded 1.19 checks found no per-scheme success-chance family; category-level chance modifiers are a different contract.

Read the target dump and actual usage before rejecting a generated name solely because it lacks a display entry. `_*.info` files can also omit supported fields: the recorded scheme schema omitted `success_desc`, `desc` and `name` used by vanilla. Cross-check the schema against working callers.

## Dynasties

`common/dynasties/` + `common/dynasty_houses/`: a house belongs to a dynasty; character history
references either via `dynasty =` or `dynasty_house =`. Legacies: `common/dynasty_legacies/` +
`common/dynasty_perks/`. Check installed `common/dynasty_perks/_dynasty_perks.info` for the
doctrine-scoped modifier key: CK3 1.21 uses `faith_character_modifier` rather than legacy
`doctrine_character_modifier`.

## Artifacts & holy-site relics

Artifact definitions are split across `common/artifacts/` (`types/`, `slots/`, `templates/`,
`visuals/`, `blueprints/`, `features/`, `feature_groups/`). Artifacts are runtime instances spawned
with `create_artifact`; a creation effect alone does not wire discovery, historical assignment, or
player acquisition (those come from `on_game_start_after_lobby`, character history, decisions,
events, or inspirations). In CK3 1.20+/1.21, `_templates.info` adds `is_holy_relic` (root =
faith, `scope:artifact` = artifact) and `_slots.info` adds `holy_site = yes`,
`available_holy_site`, and `allow_any_type_or_category = yes` for holy-site enshrinement slots.

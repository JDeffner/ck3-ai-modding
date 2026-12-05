# Native presentation

Researched against installed CK3 1.20.0.4 Crozier on 10 October 2026. Paths below are relative to `game/`; shader paths are relative to the adjacent `clausewitz/` directory. Measurements describe specific vanilla examples, not universal engine format requirements. Recheck the target consumer after a game update.

## Keep the asset families separate

| Asset | Native consumer | Measured source example | Display example |
|---|---|---|---|
| Activity list/map emblem | `ActivityType.GetIcon` | `icons/activities/activity_hunt.dds`, 80 x 80 | 40 x 40 list; 38 x 38 map |
| Activity-window header emblem | `ActivityType.GetHeaderIcon` | `icons/activities/activity_hunt_header.dds`, 164 x 164 | 60 x 60 |
| Phase glyph | Phase icon getter via flat icon widgets | `icons/activity_phases/hunt_phase.dds`, 140 x 140 | 36 x 36 timeline; 34 x 34 planner |
| Header illustration | `ActivityType.GetHeaderBackground(GetPlayer)` | `illustrations/activity_header_backgrounds/activity_hunt.dds`, 1100 x 440 | 250 x 100 list |
| Full activity scene | `ActivityWindow.GetBackground.GetTexture` | `illustrations/event_scenes/mountains.dds`, 1592 x 848 | Cropped within the activity window |

Asset paths in this table start at `gfx/interface/`. Definitions resolve icon families through `common/defines/graphic/00_graphics.txt:725-730` and header artwork through `:858`. Inspect current object-key filename conventions and supported overrides. The activity icon and its `_header` companion are different consumers.

GUI evidence: `gui/window_activity_list.gui:891`, `:950`; `gui/map_icon_layer.gui:1992`; `gui/window_activity.gui:767`, `:939-1025`; `gui/window_activity_planner.gui:503`.

Do not downscale one detailed painting into every family. The activity emblem can be painted, but a phase glyph is a flat symbol. Match native optical padding, silhouette weight, and useful detail at display size. Measured hunt phase alpha bounds are roughly `(26,20)..(115,120)` within its 140-square source. This is a fitting reference, not a mandatory rectangle for every symbol.

## Phase glyph color comes from the game

The timeline's `icon_flat_standard` uses `Icon_Flat_Standard`. `gui/shared/icons.gui:467` adds frame 7 from `gfx/interface/colors/colors_textured.dds`, using 96 x 96 frames and `blend_mode = add`. The shader adds overlay RGB and preserves base alpha: `gfx/FX/cw/pdxgui_sprite_base.fxh:253`, `:314`, `:406`.

Measured vanilla `hunt_phase`, `phase_planning`, `phase_conclusion`, `feast_phase_meal`, and `pilgrimage_phase_solo` textures have black RGB `(0,0,0)` wherever alpha is nonzero. Alpha holds the symbol and edge antialiasing. Supply black RGB plus alpha for this flat phase consumer. Do not bake in blue, multiple colors, a painted background, a border, or a disc. White RGB can saturate under additive coloring.

The timeline bar's `Color_Blue` is a separate binding. Do not change GUI colors to compensate for a wrongly colored texture. Check the symbol in both planner and timeline, including current and future states.

Intent glyphs also belong to a flat icon family. Resolve their current widgets and `ACTIVITY_INTENTS_ICON_PATH` before choosing canvas size or tint behavior; the phase canvas is not a contract for every flat icon.

## Header banner and full scene have different framing

`header_background` is separate from `background`. The schema documents the former as a triggered `reference` or texture-path shorthand, while the latter supplies `texture`, environment, and optional sound fields. See `common/activities/activity_types/_activity_type.info:895-918` and `hunt.txt:2085`, `:2229`.

The list header is mirrored horizontally, faded at its edges, and shown at alpha 0.7. Its composition must survive that treatment. The full scene uses `fittype = centercrop` and a rough-edge mask in `gui/window_activity.gui:32`. The surrounding window is 1390 x 750, but widgets occupy part of it. Read the actual scene viewport rather than treating full window size as its texture ratio.

A 2.5:1 header banner assigned to `background.texture` is enlarged and cropped into a taller view. Export a separate scene composition for that consumer. A larger output file cannot restore detail absent from a small master. Preview the actual crop and leave space for native portraits, locales, and overlays where present.

## Diagnose blur before changing formats

Measure source and DDS dimensions, visible alpha bounds, RGB, compression, and mip count. Inspect the master and decoded DDS at native size. Compare with the closest vanilla asset, then inspect the rendered result at the user's UI scale.

Measured hunt formats: list emblem is uncompressed BGRA8 with 7 mip levels; header emblem and phase glyph are uncompressed BGRA8 without mipmaps; its header banner and the mountains scene use DXT1 without mipmaps. These observations do not justify stripping every texture's mip chain. Match the intended family and the project's tested conversion pipeline.

Separate confirmed wrong bindings or inadequate resolution from possible compression damage, source softness, mip selection, or UI scaling. Mip presence alone does not prove blur. Preserve the master and inspect a decoded export before acceptance.

## Art briefs and handoff

When the user wants prompts, deliver an asset brief with filename, destination, dimensions, reference family, composition, alpha/RGB, and export requirements. Describe the scene or symbol separately from technical preparation. If a generator supplies a white silhouette, the exporter must turn it into black RGB with the correct alpha for the phase consumer.

For scenes, specify the full-window crop. For glyphs, specify one readable silhouette and forbid painted surroundings. Link the project's approved style instead of importing another mod's art direction. Do not generate or install art when the requested output is a handoff brief.

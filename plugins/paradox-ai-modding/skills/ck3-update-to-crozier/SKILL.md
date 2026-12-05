---
name: ck3-update-to-crozier
description: Update Crusader Kings III mods from 1.19.0.6 (Scribe) to 1.20.0.2 (Crozier). Use for Crozier migration or compatibility reviews, including faith and rite conversion, tenet databases, portrait or clothing blend-mask mipmaps, event overrides, and affected history and script references. Preserves researched findings and their runtime limits.
---

# CK3 Update to Crozier

Preserve the mod's intended behavior while moving it from CK3 1.19.0.6 to 1.20.0.2. This skill contains source findings checked on 2026-10-01. It is a migration guide, not a complete list of engine changes or an automatic converter. No completed mod migration or target-engine pass is implied by the research.

## Establish the inputs

Read the mod project's instructions and Git status. Identify old vanilla, target vanilla, the editable mod, dependencies, and the intended playset. Keep game installations, archived vanilla, and subscribed dependencies read-only. Preserve existing work.

Check the actual target build in `launcher/launcher-settings.json` and the executable used for testing. The researched target reported `1.20.0.2 (Crozier)`. The archived source was labelled `1.19.0.6`; its executable build was not independently verified. A data-only archive is sufficient for comparison, but a runtime test needs matching executable, `game/`, `jomini/`, and `clausewitz/` layers.

Use [the general version-transition workflow](../ck3-modding/references/version-transitions.md) for three-way comparison and validation. Use this skill's findings for the Crozier-specific decisions. The older 1.18-to-1.19 examples in that reference are not new Crozier changes.

## Select the affected work

| Mod content or symptom | Read |
|---|---|
| Religions, faiths, tenets, holy sites, religious history, or references to these objects | [Faiths and rites](references/faiths-and-rites.md) |
| White portrait/clothing textures, blend masks, or DDS export settings | [Portrait masks](references/portrait-masks.md) |
| Copied vanilla events, new hooks, relics, DLC checks, or GUI bindings | [Events and other changes](references/events-and-other-changes.md) |
| Need to establish what was measured and what remains untested | [Evidence](references/evidence.md) |

Later tests on 1.20.0.3 produced [runtime findings](../ck3-modding/references/crozier-runtime-notes.md) for religion-level government mapping, task-contract state and separate personal/institutional domiciles. Keep these build-specific observations separate from the original 1.20.0.2 source comparison.

Scan both overridden vanilla files and mod-only files. Custom events can call removed APIs or refer to objects moved into another database without sharing any path with vanilla. An empty file-conflict list does not establish compatibility.

## Apply the migration

1. Compare old vanilla with the mod to isolate intentional changes. Compare old vanilla with the target to identify new requirements. Search moved IDs and read target schemas before calling a missing path deleted.
2. Record the decisions that change gameplay: which communities remain faiths or become rites, their parents, whether a reference means a whole faith or an exact rite, holy-site roles, and dated main-rite assignments. Infer these from established mod design where possible. Ask only for unresolved choices that change that design.
3. Rebase affected definitions on the target structure and reapply the mod's behavior. Preserve inherited religion values, DLC branches, localization, comments, encoding, and unrelated edits. Remove obsolete definitions only after their replacement and consumers are accounted for.
4. Review full-file overrides for upstream changes outside the customized block. Individual event overrides can reduce this burden, but need the event-specific procedure below. Do not add unrelated new Crozier mechanics merely because they exist.
5. Review the resulting diff and reference coverage. Record unresolved dynamic references and unsupported asset cases. Do not hide them behind a successful merge, a filename rule, or a validator suppression.
6. Validate against target data and a validator that actually supports that target. Check diagnostics as well as exit status. Compare with old-mod and target-vanilla baselines as needed to distinguish inherited findings. If a compatible validator is unavailable, report that limit and use source checks plus the engine; do not treat an older validator as authoritative for new APIs.
7. Test the affected entry points in the complete target engine, using a disposable campaign or save. Read fresh logs. Update `supported_version` only as part of the completed compatibility work; the descriptor is a declaration, not a test.

For live checks use [ck3-playtest](../ck3-playtest/SKILL.md); for changed GUI bindings use [ck3-gui](../ck3-gui/SKILL.md). These shared references require installing the CK3 skill directories together.

## Completion evidence

Report source conversion, static validation, rendered checks, and gameplay checks separately. For religious content, check effective tenets and doctrines, head and holy-site behavior, conversion, character/county assignments, and every supported bookmark. For portrait masks, check the actual accessory on a character. For event priorities, restart the game before checking the winning definition.

Existing-save compatibility is a separate requirement. A working new campaign does not prove that saves containing old faith IDs, rites, or scripted state will migrate. Test copies of saves only when that support is in scope.

If automating a repeated update, retain the three source fingerprints, the mod author's choices, and the exact proposed edits. Invalidate stale previews. Do not overwrite newer work or run arbitrary migration code found in downloaded mods. The released pxtk 0.2.1 now exposes migration catalog, exact-build routes and previews; see [Toolkit commands](../ck3-modding/references/pxtk.md). Discover the installed catalog instead of assuming that a route exists for a later Crozier build. The CLI does not apply plans, and trusted local recipe code runs with host permissions.

---
name: ck3-activities
description: Create, improve, and debug Crusader Kings III activities, including planning, travel, guests, phases, custom intents, options, event pacing, rewards, and native activity artwork. Use for empty activity loops, ineffective intents, stuck phases, wrong progress icons, and blurred or cropped activity backgrounds.
---

# CK3 Activities

Build an activity whose planning choices, participant goals, events, outcome, and native presentation agree. Read the mod's instructions and identify the installed game build. Use the project's game, mod, log, and validator paths. Keep installed game and Workshop sources read-only. Install alongside [ck3-modding](../ck3-modding/SKILL.md) for shared scripting, localization, and validation.

## Start from the player's purpose

For a new activity, establish who hosts, why guests attend, what the player chooses, what can go wrong, and what persists after departure. Resolve routine details from the project. Ask only where an unresolved choice changes the activity's purpose or stakes.

For an existing activity, trace its normal entry point and reproduce the reported defect where possible. Read the activity definition, fired events, shared effects, localization, artwork, and native consumers before selecting a fix. A screenshot establishes appearance; it does not establish the texture's resolution or the cause of blur.

Choose the closest vanilla activity by behavior. `witch_ritual.txt` is useful for a small private gathering, `hunt.txt` for a shared expedition, `pilgrimage.txt` or `tour.txt` for travel and locations, and `tournament.txt` for selectable phases and locales. Use `imperial_examination.txt` for a competitive activity with participant goals. Do not copy their unrelated gates, DLC checks, or full event chains.

Read `common/activities/activity_types/_activity_type.info` and the relevant neighboring schemas in the installed game. The references below record researched relationships, not a replacement schema. Check current signatures against fresh dumps when available.

## Use the relevant reference

| Work | Read |
|---|---|
| Planning, invitations, travel, phases, event delivery, cleanup, AI | [Lifecycle and content](references/lifecycle.md) |
| Host and guest goals, target selection, AI choice, event consumers | [Custom intents](references/intents.md) |
| Activity, header, phase and intent icons; backgrounds; crop and blur | [Native presentation](references/presentation.md) |

For changes to native widgets or bindings, also use [ck3-gui](../ck3-gui/SKILL.md). For an authorized live run, use [ck3-playtest](../ck3-playtest/SKILL.md) and the project's own scenarios. These skills do not grant additional permissions.

## Implement one complete activity loop

- Make planning options change a real cost, event branch, available phase, or outcome. Keep their tooltips consistent with those effects. An option illustration and an option glyph are separate assets.
- Give intents an actual consumer. Selecting a goal must affect an event, target, chance, action, or result. The intent definition alone does not perform its advertised reward.
- Fit events to waiting, travel, and active phases. Check whether scheduled events can fire before a short phase finishes. Add locales or custom widgets only when they provide a needed player action.
- Put shared phase state on the activity and personal results on the participant. Use activity-level hooks for shared work and participant hooks for personal work. Make host-only rewards run once.
- Explain success, failure, and interruption in the activity's visible feedback. Preserve native travel and invitation behavior unless the requested design changes it. Avoid a painted window that only waits and pays a reward.
- Prepare each art asset for its actual consumer. Flat tintable glyphs, painted emblems, narrow banners, and full scenes have different contracts. Follow the project's art workflow; create an art brief when that is the requested output.

## Verify the whole boundary

Run the project's static validator and relevant localization checks after script or localization edits. Inspect new diagnostics against the pre-change state. For skill-only or art-brief work, report source and package checks without claiming a game pass.

For an implemented activity, derive a focused runtime checklist from the changed behavior. Exercise normal planning, intent selection, invitation and arrival, phase transition, intended events, conclusion, rewards, and the relevant interruption path. Include a guest or AI participant when their behavior changes. Inspect the activity log, feedback, and fresh errors. Check artwork at the user's UI scale in the planner and running activity, including active and future phase states.

Record fixes that await reload separately from behavior tested in the running build. A static pass cannot prove that a phase advances, an intent has an effect, or a texture looks correct. Report the exact remaining check if the game is unavailable.

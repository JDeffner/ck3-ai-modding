# Custom intents

Researched against CK3 1.20.0.4 Crozier on 10 October 2026. Paths are relative to `game/`. Read `common/activities/intents/_intents.info` and a current vanilla sibling; these notes explain integration rather than repeat its fields.

## Define the goal and its consumers together

An intent is a participant's selected goal. Its definition controls availability, optional target selection, invalidation, AI choice, icon, and animation. It does not automatically implement the named benefit. Plan the event or effect that reads the intent before adding a selection button.

For each new intent, identify:

- Who can select it, whether hosts and guests use the same rules, and whether it requires a target.
- Which event, action, chance, or outcome changes when it is selected.
- What counts as completion and how the participant sees that result.
- What happens if the intent or target becomes invalid.

Distinct names with identical outcomes do not create meaningful choices. A study goal can favor reading opportunities, a treasure goal can favor searching, and a teaching goal can select a pupil. These examples require the project's design approval before implementation.

## Selection and targets

Register a new intent in the activity's `host_intents`, `guest_intents`, or both. Include the default in the offered list and make it always valid for that role. Otherwise the default can be unusable even when the activity itself can start. Source: `common/activities/activity_types/_activity_type.info:742-757`.

Planning occurs before the activity fully exists. Use the option's `blocked_intents` contract where options disable goals; do not assume all final activity variables can be read in the planner.

Defining `is_target_valid` makes target selection mandatory. Keep non-targeted goals free of that block. For targeted goals, handle invalidation and ensure every event uses the selected `intent_target` in the correct character scope. Visibility, validity, and target validity are different surfaces. Sources: `_intents.info:1-39`.

AI intent selection and target selection use weighted scores. Use bounded `ai_targets` candidate lists, appropriate quick filters, and `ai_target_score`. Candidate lists already filter to activity participants. Match weights to the project's personality conventions. Sources: `_intents.info:45-80`.

## Read and complete the actual goal

Vanilla befriend events use `has_activity_intent` and `intent_target` to gate or weight content. See `events/activities/feast_activity/main_events/feast_main_befriend_events.txt:21`, `:55`, and `:103`.

Successful intent behavior explicitly completes the goal where needed. See `complete_activity_intent = yes` in `events/activities/hunt_activity/mpo_hunt_events.txt:260`. Check its current signature in effect dumps before use.

Do not assume creating a friend completes a bespoke friendship intent. `common/scripted_effects/00_relation_effects.txt:141` and `:533` recognize specific vanilla befriend/woo intent IDs and matching targets. A custom intent requires its own consumer and completion path.

`auto_complete = yes` appears in `common/activities/intents/shared_intents.txt:3` although it is absent from the intent schema. Read what the closest vanilla goal does and distinguish automatic UI completion from delivering an actual reward. Do not add it merely to hide missing gameplay.

## Presentation and acceptance

Localize the intent key and `<key>_desc`; the schema supplies `CHARACTER` and `TARGET_CHARACTER` contexts. Use valid native animations. Resolve the icon from `ACTIVITY_INTENTS_ICON_PATH` and the intent's `icon` override or key default. This is a flat tintable icon family; read [Native presentation](presentation.md) before drafting its art.

Test selection in the planner and in the running activity, then cause a real consumer to fire. Require the selected goal to change observable behavior. For targeted intents, also test an invalidated target. Check an AI participant's chosen goal and target when those branches are changed. A visible intent button alone is not acceptance.

# Lifecycle and content

Researched against CK3 1.20.0.4 Crozier on 10 October 2026. Paths below are relative to the installed `game/` directory; line anchors are research aids, not stable API contracts. Read the current schemas and working vanilla before implementing.

## Find the matching system

| Boundary | Source |
|---|---|
| Activity definition and hook scopes | `common/activities/activity_types/_activity_type.info` |
| Invitation candidate lists | `common/activities/guest_invite_rules/_invite_rules.info` |
| Intent selection and targeting | `common/activities/intents/_intents.info` |
| Between-phase visits | `common/activities/activity_locales/_activity_locales.info` |
| Weighted activity notifications | `common/activities/pulse_actions/_pulse_actions.info` |
| Activity grouping | `common/activities/activity_group_types/_activity_group_types.info` |
| Cancellation and invalidation feedback | `events/activities/activity_system_events.txt` |

Use a small working type before a large one. `witch_ritual.txt` shows a two-week phase and pulse actions without a tournament-sized system. The installed schema does not document every current field; vanilla intent `auto_complete` is one example. Establish the actual consumer before copying a field.

## Scopes determine how often work runs

Planning gates run on the prospective host. Activity `is_valid`, `on_start`, `on_invalidated`, and `on_host_death` run on the activity, with `scope:activity` and `scope:host`. Participant state hooks and `on_complete` run on characters. A host award in `on_complete` needs a host guard; see `feast.txt:4992`.

Phase `on_enter_phase`, `on_phase_active`, `on_end`, pulses, and phase invalidation also run on characters. `on_phase_active_activity` runs on the activity after participant activation hooks. Use it for shared initialization or scheduling that should occur once. Source: `_activity_type.info:328-389`.

Each phase needs a path to progression. Vanilla `witch_ritual.txt:85` schedules `progress_activity_phase_after` in `scope:activity` under a `this = scope:host` guard. Do not invent a phase `duration` field. Fixed phases use `is_predefined`; selectable phases have a separate planning contract. Check the current schema's DLC feature restriction for multi-phase creation and the project's existing requirements before extending phases.

Do not put an independent participant event chain behind a shared fixed timer without checking its maximum delay. A phase can finish while a delayed room event is still pending. Track the player's stage and validate the activity when a delayed event fires. Do not gate activity events on an unrelated self-scheme unless that is a deliberate requirement.

Being involved in an activity does not establish arrival. For on-site scenes, check active participant state and the relevant location. A visible event can remain open after its phase ends or the character leaves. Repeat phase, participant, route and resource conditions inside effect execution, as well as option availability. Provide a harmless expired choice and explain that an invalid cached choice spends or grants nothing. Do not let an old scene mutate a later phase or another expedition.

Decide what completes a shared phase when participants resolve different encounters: a scheduled end, the host's choice, or resolution by the required participants. Use the simplest policy that fits the activity. If completion waits on participants, departure or death must remove that blocker. Do not add a participant barrier to a timed vanilla-style activity without a gameplay need.

## Planning, guests, and travel

Bound both player and AI location candidates. `_activity_type.info:77-135` warns against `province_filter = all`, especially for AI. Location validity and scoring run on a province. A scripted phase location uses `location_source = scripted` and saves a `province` scope; do not substitute a county title.

Option costs and real activity costs must match the predicted cost surface. Special options can be selected before the activity exists. `blocked_intents` handles option restrictions during that planning stage; see `_activity_type.info:167`.

Invitation rules build candidate lists in host scope with `add_to_list = characters`. Guest eligibility and acceptance are separate checks. Lower rule priority numbers run first. `defaults` are appended to `rules`, so repeating a rule in both is unnecessary. Sources: `_invite_rules.info`; `_activity_type.info:567-600`.

`can_be_activity_guest` adds to global restrictions in `common/scripted_rules/00_rules.txt:960`. `guest_join_chance` runs on the invitee and has travel estimates. Check reserved guest capacity if scripts add participants later. An invitation is not proof that a character is present and active.

Characters move through Travel, Passive (arrived, waiting), and Active. Wait and maximum arrival-delay fields default to zero. Required special guests can delay the start; explicitly handle death in continuing validity. The schema's general special-guest comment conflicts with its specific `is_required` death note, so do not treat required attendance as a complete death handler. Sources: `_activity_type.info:1`, `:423`, `:604-618`.

## Events that belong to the activity

Design a visible sequence with decisions and consequences. A social gathering can make introductions lead to instruction, bargaining, or a dispute. An expedition can make entry decisions change later hazards or access. These are design examples, not mechanics to impose on every project.

Find the existing activity event hooks and effect consumers before adding a new scheduler. Use participant hooks for personal events and the activity hook for a shared encounter. Preserve the correct `activity`, `host`, location, and target scopes across the actual delayed-event chain. Read event triggers: a defined event can still never be eligible.

Locales provide visits, event entry hooks, weights, cooldowns, and their own widgets. They are useful when the player needs somewhere to act between phases. They are not required for a small event-led activity. Pulse actions provide weighted activity notifications, not a substitute for meaningful choices. Their root is the activity; saved `first` and `second` scopes can populate their notification. See `_pulse_actions.info:4` and `witch_ritual.txt:254`.

## AI, conclusion, and interruption

Hosting `ai_will_do` has different semantics from weighted-random intent or option selection: the schema describes choosing the highest eligible activity score, then using it as a percentage chance. Inspect the current AI threshold and intervals before tuning. Source: `_activity_type.info:469`; `common/defines/ai/00_ai.txt:1957`.

Treat successful completion, whole-activity invalidation, host death, and a guest leaving as separate outcomes. Vanilla whole-activity cancellation uses `invalidate_activity`; guest departure uses `cancel_travel_plan` after a cancellation check. Sources: `activity_system_events.txt:509`, `:637`. Release shared reservations and personal temporary state on the appropriate exit paths. Preserve earned results according to the design, not by accident.

Do not retain an activity reference as long-term reward storage. The schema says AI-only completed activities persist no more than one day. Transfer lasting results to their real owners during completion. Source: `_activity_type.info:856`.

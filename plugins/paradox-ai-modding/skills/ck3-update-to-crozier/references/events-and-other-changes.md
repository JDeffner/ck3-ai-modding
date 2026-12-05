# Events and other affected contracts

These findings were checked in installed 1.20.0.2 source on 2026-10-01. Apply them only where the mod uses the affected surface.

## Individual event overrides

`events/_events.info` now documents `id_override_priority`. The archived 1.19.0.6 event schema lacks this field. The target contract states:

- An event in a differently named file can override the same event ID without replacing the original file.
- Default priority is `0`, which unmodded events use.
- The largest priority wins. Definitions sharing an ID must have distinct priorities; equal priorities are an error.
- During hot reload, the edited file reloads the event regardless of priority. Restart before testing load-time precedence.

To replace a legacy full-file override, isolate each intentional event change against old vanilla, reapply it to the target event, and put the complete event definition in a mod-owned file with the required namespace. For a single mod competing only with a default-priority vanilla event, priority `1` follows the documented rule. Inspect the playset before choosing a priority when another mod also overrides that ID.

Remove the old full-file replacement only after accounting for all intentional events, namespaces, helpers, and other content it carried. Merely adding a new override file leaves the original file replacement active. Do not discard unrelated custom events when reducing an override.

This mechanism selects a definition. It does not establish field-level merging or combine two mods' changes to the same event. Such changes still need reconciliation. Source documentation confirms the priority rules; this research did not test them in the running engine. An older Tiger may also report valid target overrides as duplicate IDs, so inspect validator support rather than suppressing duplicates globally.

## Previously announced script additions

The September developer preview is no longer the only evidence for these names. They are present in the retained Crozier `script_docs` snapshot. Read the exact signatures and scope descriptions in the target dump before use:

| Surface | Confirmed lookup targets |
|---|---|
| Character relationship lists | `grandchild`, `great_grandchild`, `real_parent`, `real_grandparent`, `real_great_grandparent` list families; the corresponding `any_` triggers were checked |
| Trait hooks | `on_trait_gained`, `on_trait_lost` |
| Character creation | `on_character_created` |
| Parent removal | `clear_father`, `clear_mother`, `clear_real_father`, `clear_real_mother` |
| Birth-date triggers | `days_since_birth`, `birth_date`, `day_of_year_of_birth`, `month_of_year_of_birth`, `day_of_month_of_birth` |
| Siege hook | `on_liberation_siege_completion` |

These are optional opportunities to simplify an affected workaround. Their existence does not require rewriting working mod systems. Hook timing, saved scopes, and edge cases need their own target-engine checks. Do not assume that a creation hook and a birth hook have the same lifecycle.

## Relics and artifact overrides

PAM-prefixed content belongs to the installed By God Alone expansion. `dlc/dlc030_ce3/dlc030.dlc` names that expansion and Steam app `4232900`. PAM files and PAM sections in `game_start.txt` are not evidence that vanilla was contaminated by a mod. The earlier contamination inference was incorrect.

Current source establishes the following migration review points:

| Affected code | Target contract or evidence |
|---|---|
| Artifact template `is_holy_relic` | Root is the faith considering enshrinement; `scope:artifact` is the artifact. This field is absent from the archived 1.19.0.6 `_templates.info`. Equip/benefit triggers use their own character context. |
| `relic_war_valid_religious_artifact_trigger` | Requires eligibility for the attacker's faith, ineligibility for the defender's faith, and absence of `artifact_prevent_transfer`. Preserve those conditions in overrides. |
| Struggle relic branch | Still reads `var:relic = flag:iberian_struggle`. Do not replace all relic handling with one variable toggle or remove this separate branch. |
| Saint-relic creation | `create_relic_artifact_effect` uses `pam_saint_relic_template` and a temporary `artifact_placeholder_modifier`; surrounding code adds final modifiers and removes the placeholder. |
| Saint identity and eligibility | Extraction saves `pam_saint_relic_saint`, which the template reads. A template path alone does not reproduce the setup. |
| Starting holy-site relics | Creation uses a temporary character owner, then `set_holy_site_owner` and equip. The finalizer checks capacity. Preserve the ownership sequence and guards. |

Source entry points are `common/artifacts/templates/{_templates.info,pam_saint_relic_templates.txt}`, `common/scripted_triggers/00_artifact_triggers.txt`, and `common/scripted_effects/{pam_saint_effects.txt,02_starting_holy_site_relics_effects.txt}`.

`artifact_placeholder_modifier` has `monthly_prestige = 0.01`; it is not empty. The source supports temporary-modifier creation. It does not establish that every artifact without a modifier, or with an empty modifier, is rejected by the engine. Do not encode that untested claim as a migration rule.

The retained artifact research originally compared some schemas with 1.18. Except for a separately checked old/target difference, treat these as current contracts to preserve, not proof that every listed behavior was introduced specifically in 1.20.

## GUI and generated documentation

Refresh exact scope, trigger, effect, and GUI binding lookups from the target build. A checked-in dump or a tool's own version number does not prove which game build generated it. The inspected Toolkit changelog records a no-mod 1.20.0.2 refresh of both `script_docs` and `DumpDataTypes`; verify that the installed tooling actually contains that snapshot.

Faith and rite conversion can change the object supplied to a GUI function even when the expression still parses. Trace callers, data contexts, and localization accessors. Use target vanilla examples and the current `DumpDataTypes`, then inspect the rendered result. No complete old/new GUI API removal list was established by this research.

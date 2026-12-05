---
name: ck3-crash-reports
description: Read and compare Crusader Kings III crash reports, exception.txt, meta.yml, archived logs, and dump-analysis output. Use for CK3 crashes to desktop, startup or save-load crashes, and questions about which mod may have caused a crash. Separate observed evidence from suspected causes. Does not cover Crusader Kings II.
---

# CK3 Crash Reports

Explain what the report establishes, what remains unknown, and the smallest useful next check. Read the supplied evidence before proposing fixes. A report can identify a failing operation without identifying its cause.

## Select the right session

Start with the supplied report or folder. Otherwise read project instructions for the CK3 user directory, or use [environment.md](../ck3-modding/references/environment.md). Reports may be under `<CK3 user directory>/crashes/ck3_<date>_<time>/`; live logs are in the separate `logs/` directory. Verify paths instead of assuming that Documents is on the system drive.

Inventory candidate folders and their files before reading large logs. On Windows, use explicit UTF-8 when reading text:

```powershell
# Set this from the detected or supplied CK3 user directory.
$ck3UserDir = '<CK3 user directory>'
Get-ChildItem -LiteralPath (Join-Path $ck3UserDir 'crashes') -Directory |
    Sort-Object LastWriteTime -Descending |
    Select-Object -First 5 Name, LastWriteTime

# Set this to the selected report, not automatically to the newest folder.
$ck3ReportDir = '<selected crash directory>'
Get-ChildItem -LiteralPath $ck3ReportDir -Recurse -File |
    Select-Object FullName, Length, LastWriteTime
Get-Content -LiteralPath (Join-Path $ck3ReportDir 'exception.txt') -Encoding UTF8
Get-Content -LiteralPath (Join-Path $ck3ReportDir 'meta.yml') -Encoding UTF8
```

Match the report to the described incident using metadata, exception time, version, and log contents. Folder names and modification times help locate candidates; copied or extracted files can have new filesystem times. Preserve timezone offsets. Small differences between report and exception timestamps do not necessarily mean different sessions. If several reports fit, state which one you selected and why; ask only when the choice materially changes the answer.

Prefer logs archived inside that report. A later launch can replace live logs. Label live logs as a separate session until evidence connects them. Record missing or empty files and continue with what is available. If no crash report exists, inspect relevant live logs and establish their session; a missing report does not establish that the game did not crash.

Keep original reports, dumps, and saves intact. Extract supplied archives into a separate scratch directory. Preserve relevant live logs before any authorized restart. Keep investigation artifacts outside the shipping mod folder. Reading a report does not itself authorize launching the game, changing playsets, repairing files, or uploading evidence; retain any authorization already given for those actions.

## Read the evidence together

| Artifact, when present | Useful evidence | Limit |
|---|---|---|
| `exception.txt` | Application version, exception time and code, fault address, stack frames and module names | Unnamed frames do not identify a function or mod |
| `meta.yml` | Report time and offset, build/commit, platform, OS, hardware, listed mods and DLC | Mod display names alone do not establish revisions or load order |
| Archived `logs/debug.log` | Initialization, loaded resources, version and mod details actually recorded | Registration or discovery of a mod does not alone prove it was active |
| Archived `logs/error.log` | Parse/runtime errors, script paths, line numbers and scope context | An error can be real without causing the crash |
| Archived `logs/game.log` | Recorded game actions and debug markers | Only recorded actions are visible; absence proves little |
| `gui_warnings.log`, `database_conflicts.log` | UI warnings and conflicting definitions, when captured | These files may not be included in a report |
| `pdx_settings.txt` | Captured renderer or other settings relevant to the symptom | Do not replace historical settings with current settings |
| `last_save.ck3` | A possible reproduction checkpoint | Do not overwrite it or assume it is the exact pre-crash state |
| `minidump.dmp` or another dump | Exception context, modules and captured memory through a suitable debugger | Binary, not a text log; useful detail depends on symbols and captured memory |

Read the small exception and metadata files first. Extract relevant fields rather than pasting all metadata; launch arguments can contain credentials. Then read the beginning and end of the archived logs and search the relevant files with `rg -n`. Expand around useful matches. Retain multiline script context, timestamps and source paths; deduplicate repeated errors only in the summary, keeping their count or time span when useful.

Establish the stage of failure from evidence: startup, loading a save, a UI action, a scripted action, or advancing time. Use game-log markers and the user's action description together. Distinguish wall-clock time from in-game date. Do not infer unrecorded actions from the final log line.

For each serious lead, retain the report path, log filename and line or a short excerpt. Separate engine source locations such as `some_engine_file.cpp:123` from mod script paths. An engine source line is not a file the modder can edit.

## Interpret without inventing a cause

- Windows `C0000005` means invalid memory access. It does not by itself establish faulty RAM, exhausted memory, a null pointer, a graphics problem, or a particular mod. Distinguish the faulting instruction address from the address being accessed; the text report may not include the latter. See [Microsoft's exception explanation](https://learn.microsoft.com/en-us/shows/inside/c0000005).
- Preserve meaningful function and module names when present. An unnamed `ck3.exe` frame cannot be translated into a CK3 system from its address alone. A driver, overlay, or system module appearing on the stack is a lead, not proof of blame. Inspect the exception context rather than treating every frame as a culprit.
- The last line of `error.log` is not automatically causal. Logging may stop before the failure, and messages from different threads may interleave. An empty log does not prove correct scripts. Rank an error higher when it fits the failing action, stack context, or a controlled reproduction.
- A source defect and a crash cause are separate findings. Trace a named script or asset through the relevant mod and vanilla definitions before proposing a correction. Current source files may differ from what the crashed process loaded. Record that limit rather than attaching current line numbers to historical code as if they were identical.
- A clean static validator result does not rule out an engine crash. A modded crash does not prove the engine is blameless, and an engine exception does not prove the mod is blameless.

Compare another report when it can answer whether the same failure recurs. Record build, scenario, exception code, and available stack details. Raw absolute addresses can change with address-space layout randomization; prefer resolved functions or module-relative offsets from matching binaries when available. Do not compare offsets across different builds as if they identify the same code. Similar stacks support a shared failure path, not a proven root cause.

For dump analysis, read [Windows dumps](references/windows-dumps.md). This is optional when the text files already answer the question or no suitable debugger is available. Never imply that a dump was analyzed when it was only inventoried.

## Choose the next check

Prioritize the check that can distinguish the leading explanations. Examples include repeating the exact action from a copied checkpoint, checking a referenced asset, or comparing the same scenario in a separate test playset. Preserve dependencies when isolating mods. Loading a save after removing required mods can introduce a different failure; use a fresh campaign where necessary and describe the comparison's limits.

Do not turn ordinary log noise into a cleanup batch or prescribe reinstalling the game, deleting user data, or changing drivers without evidence. If only unsymbolized frames remain, say that the cause is undetermined and name the missing evidence that would help. Stop when the available report has been explained and the next useful check is clear.

When fixes are already authorized, continue with [ck3-modding](../ck3-modding/SKILL.md) or [ck3-gui](../ck3-gui/SKILL.md), validate changed files, and use [ck3-playtest](../ck3-playtest/SKILL.md) to reproduce through the original entry point. A source correction awaiting reload or a test that has not run is not a verified crash fix.

## Report the result

Lead with the conclusion and its limit: confirmed mechanism, supported suspect, or undetermined cause. Include the selected report and build, the few observations that support the conclusion, and the next useful action. Label hypotheses explicitly. Distinguish checks performed from proposed tests. Keep the default answer short; provide a larger report only when requested or needed to explain several incidents.

For a bug-report request, provide reproducible steps and the evidence available, without claiming tests or attachments that do not exist. Inspect excerpts for credentials and personal paths before sharing outside the local investigation. Preparing a report does not grant permission to submit it.

## Evidence basis

The artifact table was checked on 2026-10-02 against two local Windows CK3 1.20.0.3 crash bundles. Both contained the exception, metadata, settings, last save, minidump, and archived debug/error/game logs; neither contained GUI warnings or database conflicts. This is observed coverage, not a required schema for all CK3 builds. The binary dumps were inventoried, not decoded during skill authoring.

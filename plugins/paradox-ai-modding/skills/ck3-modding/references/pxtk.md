# Toolkit commands

Use the standalone `pxtk-cli` CLI or its local MCP tools when available. Both interfaces use the same operations. Use one interface per operation. Keep the direct game-source workflow when the toolkit is unavailable. This reference was checked against 0.2.1; inspect the installed version, help and tool schemas before using newer capabilities.

## Select the workspace

The plugin starts MCP with `pnpm dlx pxtk-cli@latest mcp`. The checked release needs Node.js 22.22.2 or newer and pnpm 10 or newer on PATH. Registry access is needed for downloads and refreshes. The npm `latest` tag follows new releases; pnpm's [dlx cache](https://pnpm.io/settings/node-modules#dlxcachemaxage) expires after one day by default. A new version takes effect on a later MCP server start, never mid-session. It does not install a global `pxtk` command. Direct skill installations do not load this MCP server. For CLI examples, replace `pxtk` with `pnpm dlx pxtk-cli@latest`, or install globally with `pnpm add -g pxtk-cli@latest` and repeat that install command when updating.

Start the client in the editable mod folder. The server finds the nearest `.px-toolkit/pxtk.json` by walking upward from its startup directory. The game must be explicit. For an existing mod without configuration, preview `pxtk init --game ck3 --mod . --json`, review its files, then repeat with `--write --expect <previewToken>`. Use `vic3` for Victoria 3. Initialization creates configuration exclusively and does not replace an existing file.

Configuration can contain `game`, `mod`, `gamePath`, `logsPath`, `tigerPath`, `tigerConfig`, `userDataPath`, `parents`, and `language`. Relative paths use the project folder containing `.px-toolkit`; a config outside that directory uses its own folder. The mod defaults to that same base folder. Keep machine paths in ignored local configuration or environment variables. `gamePath` accepts an installation root or data folder; omission permits Steam detection, while `null` disables it. VS Code's private machine-path settings are not read by this CLI.

CLI flags override environment variables, which override configuration. Use `--game`, `--mod`, `--game-path`, `--logs-path`, `--tiger`, `--tiger-config`, `--user-data-path`, repeated `--parent` in load order, or `--config <file>`. Environment selection uses `PX_GAME_ID` and `PX_<GAME>_GAME_PATH`, `_MOD_PATH`, `_LOGS_PATH`, `_TIGER_PATH`, `_TIGER_CONFIG`, and `_USER_DATA_PATH`. Replace `<GAME>` with `CK3` or `VIC3`.

MCP tool arguments cannot select game, mod, or config. Set these through the server's startup directory, configuration, environment, or startup flags. Each call rereads configuration. After setup, call `pxtk_status` with `{}` or run `pxtk status --json`; confirm the resolved game, editable mod, parents, source provenance, and missing capabilities before writing. A `game_required` error means selection is missing. Do not add unsupported fields to a tool call.

Keep one active Toolkit MCP registration per client. This plugin, the separate `paradox-toolkit` plugin, and a manual registration can each start the same server. Inspect existing registrations before adding another.

## Offer terminal access

During first-time setup, check whether `pxtk` is already on PATH (`Get-Command pxtk -ErrorAction SilentlyContinue` in PowerShell, or `command -v pxtk` in a POSIX shell). If it is missing, offer once: "Would you like to install the pxtk CLI so you can run it directly from your terminal? The plugin works without this optional installation." Respect an earlier answer and do not repeat the offer during ordinary modding work.

If the user chooses installation, run `pnpm add -g pxtk-cli@latest`, then check `pxtk --version` through PATH. If pnpm reports missing global-bin configuration or a new terminal is required, explain the reported setup step and verify again when it is available. Do not report success solely because the package download completed. Declining leaves the automatic MCP server and `pnpm dlx` commands available. A global CLI needs an explicit update; the MCP server continues to use its own `@latest` invocation.

## Offer a CLI bug report

When ordinary debugging suggests a pxtk CLI or MCP defect, ask first: "Would you like me to prepare a bug report for the CLI's GitHub tracker?" The destination is [JDeffner/paradox-toolkit-cli](https://github.com/JDeffner/paradox-toolkit-cli/issues). Wait for agreement before collecting report-specific diagnostics, searching issues or drafting anything. An existing explicit request to prepare a report counts as agreement. If the user declines or has not answered, continue the modding task without preparing or submitting a report. Do not repeat the offer for the same incident.

After agreement, distinguish suspected defects from invalid input, configuration errors, documented limits, game bugs and ordinary validator findings. Draft a specific title and concise body with the actual CLI or running MCP server version, interface used, OS, relevant Node/pnpm and game/validator versions, minimal reproduction steps, expected and actual results, and a short error excerpt. A global `pxtk` version may differ from the running MCP server. Mark unknowns and untested hypotheses; an unreproduced failure can be reported as such. Do not repeat writes or launches without authorization. Remove credentials, identifying machine paths and private content from the draft and search terms. Include only the minimal shareable example; do not upload full logs, saves or proprietary game/mod files by default.

Check the repository's current issue instructions and search open and closed issues for the same failure. If a matching issue exists, show its link and proposed evidence-bearing comment instead of a duplicate report. Show the complete draft and destination before submission. Agreement to prepare a report does not authorize posting it: obtain submission approval unless the user already explicitly authorized that submission. Respect a refusal; ordinary debugging permission is not publication permission.

After authorization, use an available authenticated GitHub connector or `gh issue create --repo JDeffner/paradox-toolkit-cli --title "<reviewed title>" --body-file "<draft file>"`. Keep exact multiline text in the draft file. Use the equivalent comment operation only for an approved comment. Return the actual issue or comment URL after success. If authentication or submission is unavailable, retain the draft and give the user the [new issue page](https://github.com/JDeffner/paradox-toolkit-cli/issues/new); never ask for a token in chat or claim the report was sent. Posting is optional and does not block the user's modding work.

## Released operations

The 21 MCP tools in 0.2.1 are named `pxtk_<operation>` using the operation column below. Discover the running server's tools and input schemas for exact fields; unknown arguments are rejected. Run `pxtk --help` for CLI flags. Examples preview writes unless stated otherwise.

| Operation | Work | CLI example |
|---|---|---|
| status | Confirm configuration and capabilities | `pxtk status --json` |
| search | Find identifiers and definitions | `pxtk search add_gold --json` |
| inspect | Read documentation, excerpts, examples and measured templates | `pxtk inspect add_gold --kind effect --examples --templates --json` |
| read | Read bounded saved source | `pxtk read events/mymod_events.txt --json` |
| impact | Find references, dependencies and override winners | `pxtk impact my_effect --kind scripted_effect --json` |
| conflicts | Inspect ordered mod composition | `pxtk conflicts --input <base-mod> --input <later-mod> --json` |
| rename | Rename a symbol at a source position | `pxtk rename --file events/mymod_events.txt --line 10 --column 5 --to new_name --json` |
| edit | Apply precise definition operations | `pxtk edit --file common/scripted_effects/mymod.txt --operations edits.json --json` |
| import | Copy one vanilla file or create one directory path | `pxtk import --source events/example.txt --json` or `pxtk import --directory common/traits --json` |
| package | Stage a new external release folder | `pxtk package --output <new-external-folder> --json` |
| migrate | Discover exact-build routes and preview recipes | `pxtk migrate catalog --json`; `pxtk migrate routes --from <source-build> --to <target-build> --json` |
| validate | Check saved content and Tiger findings | `pxtk validate --json` |
| playsets | Read saved launcher sets and presets | `pxtk playsets --json` |
| launch | Preview executable, arguments and load settings | `pxtk launch --playset <exact-ID-or-unique-name> --arg=-debug_mode --json` |
| init | Configure an existing mod | `pxtk init --game ck3 --mod . --json` |
| new | Prepare a new mod | `pxtk new <new-folder> --name "My Mod" --game ck3 --json` |
| create | List scaffolds or prepare script and localization | `pxtk create --json`; `pxtk create event mymod.1 --prefix mymod --json` |
| loc | Read, edit, check or synchronize localization | `pxtk loc get mymod_1_t --json`; `pxtk loc set mymod_1_t --value "Title" --json`; `pxtk loc check --language german --json`; `pxtk loc sync --source-language english --language german --json` |
| logs | Read errors or prepare a checkpoint | `pxtk logs --json`; checkpoint workflow below |
| format | Check or preview conservative indentation | `pxtk format events/mymod_events.txt --check --json` |
| image | Inspect or convert textures | `pxtk image inspect <file> --json`; `pxtk image convert <inputs> --to dds --output <mod-output> --json` |

## Review and apply

Save editor buffers before disk edits. Inspect `data.files`, including truncated previews, and keep the request options unchanged when applying. Use `--write --expect <data.previewToken>` for an authorized write, or MCP `{"write":true,"expect":"<previewToken>"}` with the same input fields. A stale token requires a fresh preview. `new`, `rename`, `edit`, `import`, `package`, and `loc sync` require the token. Other preparation writers accept it and should use it to bind the reviewed inputs. Multi-file application is not a transaction; failures report completed paths or retained partial output.

Validation is a separate contract. Before edits, use `pxtk validate --write-baseline .px-toolkit/before-change.json --json`, then `pxtk validate --baseline .px-toolkit/before-change.json --json`. MCP equivalents are `{"writeBaseline":".px-toolkit/before-change.json"}` and `{"baseline":".px-toolkit/before-change.json"}`. Do not add `write` or `expect`. Creation requires complete validation and an existing parent directory inside the mod. It never overwrites a baseline; baseline creation and comparison are mutually exclusive.

Launch uses `start`, not `write`. After reviewing the executable, arguments, selected mods, and load settings, repeat an authorized request with `--start --expect <previewToken>` or MCP `{"playset":"<ID>","args":["-debug_mode"],"start":true,"expect":"<previewToken>"}`. Omit `playset` to retain current engine load settings. Startup rejects an already-running game. An explicit playset can update the engine load file with a backup; it does not change the launcher's database selection or indexed parent mods.

Write-capable MCP tools keep their write annotations in preview mode. A client can require permission for a preview, including validation. Use the client's permission controls for the required tool; a successful read call does not establish writer access.

## Source and content limits

Inspect excerpts can omit source. Use their `continuation` fields with `pxtk_read` to start a complete read. For later pages, pass `file`, both `next` coordinates, and the returned `sourceHash`; CLI uses `--start-line`, `--start-column`, and `--source-hash`. Concatenate `text`, not display `context`, and stop when `next` is null. A changed hash requires restarting. Read paths must stay under the configured mod, dependencies, or game data.

Search and impact have upstream result caps. Impact excludes read-only callers and cannot prove dynamic-reference coverage. Conflict inputs are ordered first loaded first; omitted inputs use configured parents followed by the editable mod. Conflicts exclude vanilla, can report unknown winners, and cannot certify binary content or gameplay.

Rename positions are 1-based UTF-16 line and column positions. Dynamic references can be missed. Edit accepts `setProperties` and `upsertBlock`; CLI reads an array from `--operations`, while MCP accepts that array as `edits`. Property values and block text are script source. Review affected references before applying.

Scaffolds come from game profiles. Localization set preserves comments, version suffixes, line endings, and sibling entries. Use `--file` when several mod files define a key. New keys belong in normal localization files; vanilla overrides belong in `localization/replace`. Sync adds blank target entries with source comments and preserves existing translations. Blank entries still need translation.

Import copies one exact vanilla file byte-for-byte or creates one selected directory path without copying its contents. It never recursively copies a folder. Package applies Toolkit `.pxignore` rules and returns hashes and descriptor findings. Its destination must be absent, external to source folders, and have an existing parent. It creates no archive or Steam upload. New-mod creation needs an absent or empty destination with an existing parent; `new` and `package` destinations resolve from the server or CLI process directory. New mods still need separate launcher registration.

Image inputs can be DDS, TGA, PNG, JPEG, or WebP; outputs can be DDS, PNG, JPEG, or WebP. Conversion preserves inputs and never replaces existing output. Use `--width`, `--height`, and `--fit` for resizing. JPEG needs `--background` when alpha is present. DDS `auto` chooses BC3 for transparency and BC1 otherwise; BGRA8 is available. Output has one mip level. It does not create mip chains, cubemaps, texture arrays, or material setup.

## Migration preparation

Use `migrate catalog` to find available recipe IDs and exact supported builds. Preview with `pxtk migrate preview --recipe <ID> --source-game-path <old-game-data> --target-game-path <target-game-data> --answers answers.json --json`. Supply answers only when the recipe asks for them. CLI reads an answer object from a file; MCP accepts it directly as `answers`. Exact build roots and launcher metadata are checked. A route or prepared plan does not certify compatibility, and this adapter has no apply or restore operation.

For a local CommonJS recipe, first inspect `pxtk migrate catalog --recipe-file <file> --json` without trust. Review the code and returned hash before an authorized repeat with `--trust <sha256>`. Trusted code runs with host filesystem and network permissions; the worker is not a sandbox. Its imported dependencies are outside that artifact hash, so use bundled code. Cancellation, timeout, or worker isolation does not undo arbitrary recipe side effects.

## Runtime evidence

Before reproducing a game issue, create a new checkpoint with `pxtk logs checkpoint --output .px-toolkit/before-test.json --write --json`, then use `pxtk logs --since .px-toolkit/before-test.json --json`. Checkpoint output is exclusive. Read `resetReason`, `pendingBytes`, and unparsed records; the reader retains multiline context and groups repeated errors. Logs alone do not prove the intended behavior worked.

A selected validation file list focuses structural checks only; Tiger still checks the whole mod. Read `complete`, compatibility, and scope. Missing or failed Tiger makes validation incomplete. An explicit warning that the game is newer than Tiger supports also makes it incomplete, preserves findings, and refuses baseline creation or comparison. `compatibility.status: "unknown"` is not certified version support. Exit 1 can mean findings, no match, ambiguity, or formatting differences; exit 2 means invalid input, incomplete checks, cancellation, or execution failure.

The release has Windows and Ubuntu package checks. Windows launch has process-fixture coverage. Linux fixtures use an isolated process namespace; on an ordinary host, unreadable same-user processes can cause `process_probe_failed`. Real Linux game startup remains unverified. macOS startup is unsupported. Launch requires installed launcher metadata and canonical user-data paths; metadata-format archived mods and user-directory redirection are unsupported. Its one-second process observation does not prove loading or gameplay. Use the relevant modding, GUI, or playtest skill for those checks.

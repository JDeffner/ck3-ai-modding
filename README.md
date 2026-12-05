<p>
  <img src="assets/branding/paradox-ai-modding-banner.png" alt="Paradox AI Modding" width="100%">
</p>

Skills for building and testing **Crusader Kings III** and **Victoria 3** mods with Codex or
Claude Code. The agent works from your installed game's documentation and vanilla examples,
validates changes, and distinguishes static checks from in-game evidence.

One plugin provides nine shared skills and local Paradox Toolkit tools. You supply the game and mod project. The bundled MCP server also requires Node.js 22.22.2 or newer and pnpm 10 or newer; direct skill installations can work without the Toolkit.

| Skill | Purpose |
|---|---|
| [ck3-modding](plugins/paradox-ai-modding/skills/ck3-modding/SKILL.md) | Scripts, localization, setup, and compatibility |
| [ck3-gui](plugins/paradox-ai-modding/skills/ck3-gui/SKILL.md) | Native windows, HUD integration, layout, and bindings |
| [ck3-activities](plugins/paradox-ai-modding/skills/ck3-activities/SKILL.md) | Activity phases, custom intents, events, travel, guests, and native artwork |
| [ck3-bookmarks](plugins/paradox-ai-modding/skills/ck3-bookmarks/SKILL.md) | Starting-character cards, title/portrait presentation, map highlights and weekly starts |
| [ck3-encyclopedia](plugins/paradox-ai-modding/skills/ck3-encyclopedia/SKILL.md) | Game concepts, aliases, linked reference entries, and native encyclopedia navigation |
| [ck3-playtest](plugins/paradox-ai-modding/skills/ck3-playtest/SKILL.md) | Live checklists, visual checks, and retests |
| [ck3-crash-reports](plugins/paradox-ai-modding/skills/ck3-crash-reports/SKILL.md) | Crash reports, archived logs, exception evidence, and next diagnostic checks |
| [ck3-update-to-crozier](plugins/paradox-ai-modding/skills/ck3-update-to-crozier/SKILL.md) | Migrate 1.19.0.6 mods to Crozier 1.20.0.2, with source evidence and runtime limits |
| [vic3-modding](plugins/paradox-ai-modding/skills/vic3-modding/SKILL.md) | Scripts, economy, politics, GUI, and documentation lookup |

## Quick start

```bash
git clone https://github.com/JDeffner/paradox-ai-modding.git
cd paradox-ai-modding
```

Install for your client:

```bash
# Codex
codex plugin marketplace add .
codex plugin add paradox-ai-modding@personal

# Claude Code
claude plugin marketplace add .
claude plugin install paradox-ai-modding@paradox-ai-modding
```

Start a new session in your mod project, configure its game and log paths, and request a concrete change. The plugin starts the local Toolkit MCP server with `pnpm dlx pxtk-cli@latest mcp`. pnpm downloads the CLI and its dependencies, then reuses its cache. The first download and later refreshes require registry access. pnpm's [dlx cache](https://pnpm.io/settings/node-modules#dlxcachemaxage) expires after one day by default, so a new release may wait for cache expiry and the next MCP server start. A running server does not update mid-session. This provides the Toolkit tools in your agent session; it does not add `pxtk` to your system PATH.

During first-time setup, the agent offers an optional global CLI installation if `pxtk` is missing from PATH. If you accept, it runs `pnpm add -g pxtk-cli@latest` and checks `pxtk --version`. This lets you run `pxtk` directly in your terminal. The plugin works without this global installation. Run the install command again when you want to update the global CLI.

Direct skill installations do not load the MCP configuration. Use `pnpm dlx pxtk-cli@latest <command>` or the optional global CLI. See [Installation](https://github.com/JDeffner/paradox-ai-modding/wiki/Installation) for direct skills, development loading, and updating older installations.

Install all eight `ck3-*` directories together for direct CK3 use; they share references. `vic3-modding` can be installed independently. Keep one active copy of each skill per client. Maintained sources are under `plugins/paradox-ai-modding/skills/`; update those sources before replacing installed copies or plugin caches.

## Toolkit integration

The skills describe modding workflows and evidence requirements. The separately released [Paradox Toolkit CLI](https://github.com/JDeffner/paradox-toolkit-cli) supplies local MCP tools for source lookup, validation, guarded edits, localization, textures, playsets, staging and migration previews. The plugin follows npm's `latest` tag, so CLI releases can reach users without a plugin update. The packaged guide was checked against 0.2.1 and its 21 tools; inspect the running server's version and tool schemas for newer releases. No Toolkit checkout or VS Code installation is needed.

Start the agent in the mod project and configure the Toolkit there. Read the packaged [Toolkit command guide](plugins/paradox-ai-modding/skills/ck3-modding/references/pxtk.md) for configuration, preview tokens and capability limits. Use one MCP server for the project: if this plugin supplies `pxtk`, disable a duplicate manual server or the separate tools-only `paradox-toolkit` plugin. A globally installed CLI can remain available.

Migration tools prepare plans; they do not apply them or certify game compatibility. Static checks, successful startup and rendered gameplay remain separate evidence. Direct game-source workflows remain available when the Toolkit is unavailable.

If the agent encounters a suspected CLI or MCP bug, it first asks whether you want a report prepared for the [CLI issue tracker](https://github.com/JDeffner/paradox-toolkit-cli/issues). Only after you agree does it collect report details, check duplicates and draft the report. You review the draft before authorizing publication. Private paths and credentials are removed. If GitHub access is unavailable, the agent provides a ready-to-paste draft. Declining leaves the agent focused on your modding task.

## Documentation

The **[wiki](https://github.com/JDeffner/paradox-ai-modding/wiki)** contains the full guides:

- [CK3 setup](https://github.com/JDeffner/paradox-ai-modding/wiki/CK3-Getting-Started)
  and [Victoria 3 setup](https://github.com/JDeffner/paradox-ai-modding/wiki/Victoria-3-Getting-Started)
- [Workflows](https://github.com/JDeffner/paradox-ai-modding/wiki/Workflows),
  [tools](https://github.com/JDeffner/paradox-ai-modding/wiki/Tools), and
  [troubleshooting](https://github.com/JDeffner/paradox-ai-modding/wiki/Troubleshooting)
- [Adding another Paradox game](https://github.com/JDeffner/paradox-ai-modding/wiki/Adding-a-Game)
- [Architecture](https://github.com/JDeffner/paradox-ai-modding/wiki/Architecture)
  and [maintenance](https://github.com/JDeffner/paradox-ai-modding/wiki/Maintenance)

Current game files and fresh dumps take precedence over the bundled references. Packaging
checks do not certify game behavior or every imported recipe.

Contributions: [CONTRIBUTING.md](CONTRIBUTING.md). Security reports: [SECURITY.md](SECURITY.md).
Licensed under [GPL-3.0](LICENSE).

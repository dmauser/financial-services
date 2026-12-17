# Changelog

All notable changes to the **financial-services** GitHub Copilot CLI extension and plugin marketplace are documented here. Versioning follows [Semantic Versioning](https://semver.org/).

The version field in `package.json` is bumped exactly once per branch (single patch bump) by the repo's pre-commit hook (`scripts/version_bump.py`) and enforced on PRs by the `version-bump` GitHub Action — same policy as every other plugin in this repo.

## [Unreleased]

## [0.4.6] - Changelog catch-up

- Documentation only: adds the 0.4.4 and 0.4.5 entries below. No functional changes.

## [0.4.5] - Upstream sync: wealth-management removal

- **Merged 15 upstream commits** from `anthropics/financial-services` (#1). Conflicts resolved: kept this fork's generated `.claude-plugin/marketplace.json`; kept both the fork's copilot-cli drift note and upstream's new `.ps1` pure-ASCII rule in `CLAUDE.md`.
- **Upstream removed the `wealth-management` vertical** (anthropics/financial-services#349). Effects on the port:
  - `verticals/wealth-management/` mirror removed. `scripts/sync-copilot.py` now prunes mirror dirs (verticals and specialists) whose source is gone, and `scripts/check.py` flags any orphaned mirror.
  - Slash commands: `/client-review`, `/client-report` and `/proposal` now point at the skill copies `meeting-prep-agent` still bundles. **`/financial-plan`, `/tlh` and `/rebalance` are removed** along with their skills. 36 commands now (11 agents + 25 skills), down from 39.
  - The umbrella plugin bundles 63 unique skills (was 66).
  - `check.py` treats `meeting-prep-agent`'s `client-report`, `client-review` and `investment-proposal` as agent-owned skills (no vertical source), and fails if any `commands/MAPPING.md` row points at a file that doesn't exist.
  - `registry.mjs` presence text computes the slash-command count instead of hardcoding 39, and no longer advertises `/financial-plan`, `/tlh` or `/rebalance`. README, `RECOMMENDATIONS.md` and `CLAUDE.md` counts updated.
- **Fix: `plugin-validate` CI.** The generated `.claude-plugin/marketplace.json` carried top-level `displayName` and `_generated` keys that `claude plugin validate` rejects, so plugin-validate had failed on `main` since 0.4.2. The generator no longer writes them; the "generated, do not edit" note is now part of `description`.

## [0.4.4] - Umbrella orchestrator, upstream-sync and tooling fixes

- **Umbrella orchestrator.** The routing agent (`agents/financial-services.md`) listed six connectors that don't exist (`capiq`, `msft365`, `sec`, `web`, `polygon`, `alpaca`) and still said `.mcp.json` shipped them disabled. It now lists the real catalog from `mcp/.mcp.json.template` and explains that `.mcp.json` ships empty and how to opt in.
- **Computed counts.** Specialist, skill and slash-command counts in the umbrella `plugin.json`, the marketplace description and the plugin README are computed by `sync-copilot.py` instead of hardcoded.
- **Fix: `financial-analysis/.mcp.json` was invalid JSON** (missing comma after `egnyte`, unclosed `box` block, inherited from upstream). `check.py` now parses every `.mcp.json` and `.mcp.json.template`.
- **Fix: upstream-sync workflow**, which had failed on every run:
  - `gh` resolved the default repo to the `upstream` remote, so label and PR calls went to `anthropics/financial-services`. Pinned with `GH_REPO`.
  - Creates the `upstream-sync` label (needs `issues: write`) and no longer lets a label problem block the PR.
  - Reuses a single `sync/upstream` branch and updates its open PR, instead of pushing a new timestamped branch every run (172 orphaned branches were cleaned up). A run is skipped while that branch has manual commits, so a hand-resolved conflict isn't overwritten.
  - Conflicts on the fork-generated `.claude-plugin/marketplace.json` are resolved to this fork's version automatically.
  - `actions/checkout@v5`, `actions/setup-python@v6` (Node 20 deprecation).
- **Fix: version bumps were skipped on Windows.** `scripts/version_bump.py` passed backslash paths to `git show <ref>:<path>`, so every plugin looked new and the pre-commit hook never bumped anything. It now uses POSIX paths.
- `CLAUDE.md` and `.github/copilot-instructions.md`: `.claude-plugin/marketplace.json` is generated in this fork; don't hand-edit it or register agents in it.

## [0.4.3] - Empty MCP servers in umbrella by default

- **Bug fix.** Copilot CLI's plugin host attempts to connect to every server listed in a plugin's `.mcp.json` on plugin load, **ignoring `disabled: true` flags**. The 0.4.2 umbrella shipped the full 12-connector catalog with `disabled: true`, but Copilot CLI tried to connect anyway, surfacing user-visible "Failed to connect to MCP server" errors for paid connectors (Daloopa, Moody's, FactSet, S&P Global, Morningstar, ...).
- **Fix:** umbrella plugin's `.mcp.json` now ships with an **empty `mcpServers: {}`** object. The full 12-connector catalog still ships in a sibling `.mcp.json.template` for opt-in copy-paste. Plugin README documents the enabling flow. Path A behavior (`copilot-cli/mcp/.mcp.json.template` -> `npx financial-services mcp enable <name>`) is unaffected.

## [0.4.2] - Repurpose root .claude-plugin marketplace as Copilot umbrella

- **Critical fix.** Copilot CLI's `marketplace add <owner>/<repo>` ONLY reads `.claude-plugin/marketplace.json` at the repo root - `.copilot-plugin/` is ignored (verified empirically by user 2026-06-14: `Marketplace "financial-services-copilot" not found`). The 0.4.0/0.4.1 dual-marketplace approach didn't work.
- **Fix:** `scripts/sync-copilot.py` `sync_copilot_marketplace()` now writes the repo-root `.claude-plugin/marketplace.json` directly, replacing the upstream per-specialist marketplace with a Copilot-only one (name `financial-services-copilot`, single `financial-services` umbrella plugin entry pointing to `./copilot-cli/plugins/financial-services`). The upstream Anthropic per-specialist marketplace remains available unchanged from `anthropics/financial-services` directly.
- One-shot install now actually works:
  ```text
  copilot plugin marketplace add dmauser/financial-services
  copilot plugin install financial-services@financial-services-copilot
  ```
- Removed `copilot-cli/.copilot-plugin/` (was unreachable - Copilot CLI doesn't scan that path).
- Removed root `.copilot-plugin/` (introduced in 0.4.1, also unreachable).
- `.github/workflows/upstream-sync.yml`: reviewer checklist now flags `.claude-plugin/marketplace.json` as intentionally divergent from upstream — discard upstream's version on every sync; check.py drift-fails otherwise.
- `scripts/check.py` 4d.5: drift-check now targets the root `.claude-plugin/marketplace.json` instead of `copilot-cli/.copilot-plugin/`.
- `.github/copilot-instructions.md`: marketplace install snippet updated to umbrella plugin.
- `copilot-cli/package.json` `files`: dropped the `.copilot-plugin` entry (no longer exists).

## [0.4.1] - Repo-URL umbrella install (superseded - did not actually work)

- Added root `.copilot-plugin/marketplace.json` thinking Copilot CLI would scan it alongside `.claude-plugin/`. It does not. Fixed in 0.4.2 by writing the umbrella marketplace to `.claude-plugin/` directly.

## [0.4.0] - Path B umbrella plugin

- **New umbrella plugin.** Adds a single Path B install that bundles every Claude for Financial Services specialist + skill + slash command + a markdown orchestrator. Source at `copilot-cli/plugins/financial-services/` is **generated** by `scripts/sync-copilot.py` from the canonical `plugins/` tree. Layout follows the standard Claude/Copilot plugin format (flat `agents/<slug>.md`, `skills/<name>/SKILL.md`, `commands/<name>.md`).
  - 11 agents (10 specialists + 1 orchestrator at `agents/financial-services.md`)
  - 66 unique skills (deduped across vertical + partner-built + specialist-bundled sources)
  - 39 slash commands (flat copies of the existing `copilot-cli/commands/{agents,skills}/` wrappers)
  - 12 MCP connector templates at `.mcp.json` (disabled by default)
  - The orchestrator's system prompt instructs the model to mirror the Path A `fs_capabilities` behavior: list specialists + slash commands when asked, route incoming requests to the right specialist for any other ask. Markdown only - the in-process `fs_*` tool registration still requires Path A.
- **New Copilot-dedicated marketplace** at `copilot-cli/.copilot-plugin/marketplace.json` registering only the umbrella plugin. **Kept entirely separate from the upstream-tracked root `.claude-plugin/marketplace.json`** so daily syncs from `anthropics/financial-services` never conflict on it. Install:
  ```text
  git clone https://github.com/dmauser/financial-services
  cd financial-services
  copilot plugin marketplace add ./copilot-cli
  copilot plugin install financial-services@financial-services-copilot
  ```
  (The marketplace name is `financial-services-copilot` and is registered separately from the upstream `claude-for-financial-services` marketplace - install both if you want both.)
- `scripts/sync-copilot.py` gains `sync_umbrella(dest=...)` and `sync_copilot_marketplace(dest_dir=...)` functions, both accepting an optional output path so `scripts/check.py` can regenerate into a temp dir and diff against the committed copies. Drift detection is now byte-for-byte enforced.
- `scripts/check.py` 4d.5 - new drift check for the umbrella tree and the Copilot marketplace JSON; verified it actually fails when the committed tree is hand-edited.

## [0.3.2] - Cleanup

- Remove `copilot-cli/.copilot-plugin/` (the speculative empty marketplace). Empirical testing confirmed Copilot CLI adopts Claude's plugin format verbatim and reads root `.claude-plugin/marketplace.json` directly. *(Subsequently restored in 0.4.0 with a different purpose - Copilot-dedicated marketplace registering only the umbrella plugin.)*

## [0.3.1] - Pre-existing on `main` (superseded)

- Earlier attempt at fixing the marketplace install via a generated root `.copilot-plugin/marketplace.json`. Replaced by the docs fix in 0.3.2 once empirical testing showed Copilot CLI uses `.claude-plugin/` instead.

## [0.3.0] - Real slash commands

- Register **41 slash commands** with the Copilot CLI host via the `@github/copilot-sdk/extension` `joinSession({ commands })` API:
  - **12 command-agents**: `/dcf`, `/lbo`, `/comps`, `/3-statement-model`, `/debug-model`, `/cim`, `/merger-model`, `/earnings`, `/initiate`, `/ic-memo`, `/financial-plan`, `/client-review`.
  - **27 command-skills**: `/buyer-list`, `/teaser`, `/one-pager`, `/process-letter`, `/deal-tracker`, `/morning-note`, `/sector`, `/screen`, `/catalysts`, `/thesis`, `/earnings-preview`, `/model-update`, `/dd-checklist`, `/dd-prep`, `/unit-economics`, `/returns`, `/source`, `/screen-deal`, `/portfolio`, `/value-creation`, `/ai-readiness`, `/tlh`, `/rebalance`, `/proposal`, `/client-report`, `/competitive-analysis`, `/ppt-template`.
  - **2 discovery commands**: `/fs-help` + `/finance-help` alias — render the `fs_capabilities` map.
- Slash commands are parsed from the canonical `commands/MAPPING.md`. Adding a row + `python scripts/sync-copilot.py` is the only step needed to surface a new slash command on the next extension load.
- Each handler reads the underlying `commands/agents/<name>/agent.md` or `commands/skills/<name>/SKILL.md` workflow markdown and forwards it (with the user's args appended as `User input: …`) into the session via `session.send()`. The agent then executes the workflow as a normal user turn.
- The 39 underlying `fs_cmd_*` / `fs_cmd_skill_*` MCP tools continue to work unchanged — slash-command registration is additive.
- Banner + presence note updated to advertise slash commands.

## [0.2.1] - Emoji + table capabilities output

- `fs_capabilities` now renders a finance-desk-style markdown table with emoji icons (📊 Earnings Review, 📒 GL Reconciliation, 🎯 Pitch Deck / M&A, 💰 Valuation Review, 🏦 Investment Banking, 💼 Private Equity, …) for both the 10 specialists and 9 verticals, plus a per-specialist / per-vertical skills detail section.

## [0.2.0] - Fix extension loading

- **BREAKING**: rewrote `extension.mjs` and `registry.mjs` to match the actual `@github/copilot-sdk/extension` contract (`joinSession({ tools, hooks })`). The previous `session.registerAgent`/`registerSkill`/`registerMcpServer` calls were not real SDK methods, which caused the extension to show as **failed** in `Manage Extensions`.
- Tools are now generated from the install tree at module load: every specialist agent, specialist skill, vertical skill, and slash-command agent/skill becomes a discovery tool the model can call (`fs_<slug>_role`, `fs_<slug>_skill_<name>`, `fs_<vertical>_skill_<name>`, `fs_cmd_<name>`, `fs_cmd_skill_<name>`).
- New ambient tools: `fs_capabilities` (full map), `fs_instructions` (compliance posture), `fs_mcp_status` (enabled connectors).
- Presence note injected via `onSessionStart` + `onUserPromptSubmitted` hooks so the agent learns the extension is available from turn 1.
- Added a thin root `package.json` so `npx -y github:dmauser/financial-services init` works (npm requires a root manifest before it will run any bin).

## [0.1.0] - Initial port

- Scaffold `copilot-cli/` subtree with `bin/cli.mjs` installer, `extension.mjs` + `registry.mjs` entrypoints.
- Mirror all 10 named agents under `extensions/financial-services/specialists/<slug>/`.
- Mirror all 9 verticals (7 first-party + LSEG + S&P partner-built) under `verticals/`.
- Ship `mcp/.mcp.json.template` with all 12 MCP connectors disabled by default.
- Split slash commands: high-value workflows become per-command agents; the rest become trigger-only skills.
- `instructions/AGENTS.md` carries the compliance posture (no autonomous decisioning, all output staged for human sign-off).
- Native `/plugin marketplace add dmauser/financial-services` install path via `.copilot-plugin/marketplace.json`.
- `npx -y github:dmauser/financial-services init` install path.

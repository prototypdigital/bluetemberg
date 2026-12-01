# Bluetemberg :light_blue_heart:

[![npm version](https://img.shields.io/npm/v/bluetemberg.svg)](https://www.npmjs.com/package/bluetemberg) [![CI](https://github.com/prototypdigital/bluetemberg/actions/workflows/ci.yml/badge.svg)](https://github.com/prototypdigital/bluetemberg/actions/workflows/ci.yml) [![license](https://img.shields.io/npm/l/bluetemberg.svg)](LICENSE)

**One `llm/` folder for your AI coding rules, emitted to every tool your team uses, with a CI check that fails when the generated files drift.**

Write rules, agents, skills, guardrails and MCP servers once, as plain Markdown and JSON under `llm/`. `bluetemberg sync` writes `AGENTS.md` plus the native files each tool reads (Cursor, Claude Code, GitHub Copilot, Gemini CLI (Enterprise), Antigravity CLI, Devin Desktop (formerly Windsurf) and OpenAI Codex), each in that tool's own format with path scoping translated. Commit the output and run `bluetemberg sync --check` in CI: it exits 1 when a generated file was hand-edited, is missing, or outlived its source.

```mermaid
flowchart LR
  src["llm/<br/>rules · agents · skills<br/>guardrails · mcp.json"] --> sync["bluetemberg sync"]
  sync --> cursor[".cursor/"]
  sync --> claude[".claude/ + CLAUDE.md"]
  sync --> copilot[".github/instructions/ agents/ skills/"]
  sync --> agents["AGENTS.md + .agents/ + .codex/"]
  sync --> devin[".devin/"]
  ci["CI: bluetemberg sync --check"] -. "exit 1 on drift" .-> sync
```

> Published on npm as [`bluetemberg`](https://www.npmjs.com/package/bluetemberg) — MIT licensed. Requires **Node.js 20+**.

**[prototypdigital.github.io/bluetemberg →](https://prototypdigital.github.io/bluetemberg/)** — install guide, pack browser, and docs.

Content that belongs in more than one repo can also come from versioned npm packs instead of copy-paste, with integrity and registry-signature checks on install and rules gated on the installed framework version. That layer is optional and comes later in this README: see [Shared packs](#shared-packs-versioned-and-verified).

## Try it in 5 minutes

In an existing project with a `package.json` (Node.js 20+):

```bash
npx bluetemberg init --non-interactive --profile frontend --platforms claude,cursor --omit-github
# write your own content: llm/rules/*.md, llm/agents/*.md, llm/skills/<name>/SKILL.md
npx bluetemberg sync          # write .claude/, .cursor/ and AGENTS.md from llm/
npx bluetemberg sync --check  # what CI runs: exit 1 if any generated file drifted from llm/
```

`init` writes `bluetemberg.config.json`, `AGENTS.md`, `CLAUDE.md`, `llm/packages.json` and two `package.json` scripts; `--omit-github` skips the optional GitHub repository files. A rule is a Markdown file with a `description` and a `scope` glob in its frontmatter; sync turns the scope into Cursor `globs`, Claude Code `paths`, Copilot `applyTo` and so on. Commit the generated files and add `npx bluetemberg sync --check` to the CI pipeline you already have (Bluetemberg never writes workflow files). `npx bluetemberg sync --check --diff` shows what drifted, and `npx bluetemberg uninstall` removes everything again.

The profile also lists starter packs in `llm/packages.json`. Sync works without them; `npx bluetemberg install` downloads them and refuses any whose SHA-512 or registry signature fails. See [Quickstart](https://github.com/prototypdigital/bluetemberg/wiki/Quickstart) for a walkthrough with the expected output.

## "But everything is converging on AGENTS.md."

Good, and Bluetemberg writes it. `AGENTS.md` is one always-on file. Path-scoped rules, subagents, skills, MCP servers and hooks still live in each tool's own directory and format: `.cursor/rules/*.mdc` with `globs`, `.claude/rules/` with `paths`, `.github/instructions/` with `applyTo`, `.codex/agents/*.toml`, `.devin/hooks.v1.json`. Sync emits all of them from the same `llm/` source, and folds rules into `AGENTS.md` only for the tools that read nothing else (Codex, Gemini CLI), so no tool loads a rule twice.

|                        | Shared `AGENTS.md`           | `bluetemberg sync`                                                        |
| ---------------------- | ---------------------------- | ------------------------------------------------------------------------- |
| Always-on project text | yes                          | yes (it writes `AGENTS.md`)                                               |
| Rules scoped by path   | one file per directory       | each rule scoped by glob, in every tool's native frontmatter              |
| Agents and skills      | no                           | `.claude/`, `.cursor/`, `.github/`, `.agents/`, `.codex/` from one source |
| MCP servers            | no                           | merged into each tool's MCP config, hand-added servers kept               |
| Guardrails             | prose the assistant may skip | compiled into hooks the tool enforces                                     |
| Drift detection        | none                         | `sync --check` fails CI on edited, missing or stale generated files       |

## Install

```bash
npx bluetemberg init
```

Or add it as a dev dependency:

```bash
npm install -D bluetemberg
# or
pnpm add -D bluetemberg
```

Agents and CI never get a usable TTY, so **`init`** also supports deterministic paths:

```bash
# Profile defaults (+ optional overrides) without prompts
npx bluetemberg init --non-interactive --profile devops

# Full answers from JSON (matches the `InitAnswers` field list in packaged types / `bluetemberg --help --json`)
npx bluetemberg init --config ./bluetemberg.init.json

# Quiet CI logs (still check exit codes; pairs with `--non-interactive` or `--config`)
npx bluetemberg init --non-interactive --profile devops --silent

# Machine-readable catalogs (profiles, rules, agents, skills, MCP presets, CLI flags)
npx bluetemberg --help --json
```

Developing from a clone: run `npm run build` before `bin/cli.js` — the CLI imports `dist/` (including `--help --json` and preset validation constants).

The interactive wizard will ask you to pick:

- **Team profile** — Frontend, Backend, Full-stack, DevOps / Platform, **pure-infra** (infrastructure-only repos), **agentic** (LLM-heavy / AI workflow projects), **design-engineer** (UI craft, design-to-code), or Custom — sets defaults for rules, agents, and skills (`--profile agentic` in headless runs)
- Target platforms (Cursor / Claude / Copilot / Gemini CLI Enterprise / Antigravity CLI / Devin Desktop (formerly Windsurf) / OpenAI Codex)
- **Stacks** — detected from the project and pre-checked (e.g. Payload 3.4.1, Next 15); drive which rules, agents and skills apply by version, written to config `stacks` (`--stacks payload@3.4.1,nextjs@auto` in headless runs)
- **Rule source** — versioned **rule collections** from the registry, or **empty** (bring your own rules / point at an external rule repo)
- Rule collections, agents and skills pre-selected by profile, with stack-specific packs pre-selected only when their stack is detected (see wiki **Profiles**)
- Specialist agents (frontend, test, docs, a11y, infra, security, devops)
- Skills (patterns, docs-upkeep, workspace-hygiene, code-review, api-design, etc.)
- MCP presets via `llm/mcp.json` → a merged root `.mcp.json` (Claude Code, VS Code, Copilot CLI), `.cursor/mcp.json` and the Codex `config.toml` block (interactive, context7, figma, github)
- **External rule sources** (optional) — pull rules from a GitHub repo, PRPM, or cursor.directory, translated to native format and pinned in `llm/rule-sources.json` (`--sources <csv>` in headless runs)
- **GitHub repository files** (optional) — Dependabot, issue/PR templates, CODEOWNERS, CONTRIBUTING, LICENSE, CODE_OF_CONDUCT, SECURITY. Bluetemberg never writes CI/CD workflows, and never overwrites a file that already exists (`--force` to replace; `--omit-github` to skip them in headless runs)

You can also add **`llm/hooks.json`** (Cursor hooks), **`llm/hooks.claude.json`** (Claude Code hooks — honored from the project's own `llm/` only; packs cannot ship them), **`llm/commands/*.md`** (slash commands) and **`llm/prompts/*.md`** (prompt files), both synced as skills to every platform, with the deprecated `.claude/commands/` and `.github/prompts/` outputs still written for now (a later release drops them), and optional **`adapters`** in `bluetemberg.config.json` for custom ESM emitters; see the wiki (_Writing Hooks_, _Writing Commands_, _Writing Prompts_, _Adapters_).

It scaffolds `llm/` as the vendor-neutral source of truth, generates platform-specific files, and patches `.prettierignore` to protect your prose files from the formatter.

## What it creates

```
your-project/
├── bluetemberg.config.json     # Platforms, targets, stacks, profile
├── AGENTS.md                   # Project context for AI tools (rules block appended if Codex or Gemini selected)
├── CLAUDE.md                   # `@AGENTS.md` import + Claude-specific notes (if Claude selected)
├── llm/
│   ├── packages.json           # Packs to install, with semver ranges — commit
│   ├── packages-lock.json      # Resolved versions + integrity hashes — commit
│   ├── rules/                  # Your own vendor-neutral rules
│   ├── agents/                 # Your own agent definitions
│   ├── skills/                 # Your own skill workflows
│   ├── guardrails/             # Optional — enforced hooks (Claude Code, Cursor, Copilot, Devin, Codex)
│   ├── mcp.json                # Optional — MCP presets and/or inline servers
│   ├── mcp-managed.json        # Generated — which .mcp.json / .agents/mcp_config.json servers sync owns; commit
│   ├── hooks.json              # Optional — Cursor hooks
│   ├── hooks.claude.json       # Optional — Claude Code hooks (project-local only)
│   ├── commands/               # Optional — slash commands, synced as skills
│   └── prompts/                # Optional — prompt files, synced as skills
├── .bluetemberg/packs/         # Installed pack cache — gitignored
├── .mcp.json                   # Managed servers only (Claude Code, VS Code, Copilot CLI) — the rest is yours
├── .cursor/rules/ agents/ skills/   # Generated — do not edit
├── .cursor/mcp.json, hooks.json     # Generated (Cursor) — do not edit
├── .claude/rules/ agents/ skills/ commands/   # Generated — do not edit (commands/ deprecated)
├── .claude/settings.json       # Generated keys only (`hooks`, marketplace) — the rest is yours
├── .github/instructions/ agents/ skills/ prompts/   # Generated — do not edit (prompts/ deprecated)
├── .github/copilot-instructions.md  # Copy of AGENTS.md for Copilot — do not edit
├── .github/hooks/bluetemberg-guardrails.json  # Generated guardrail hooks (Copilot) — other files in .github/hooks/ are yours
├── .gemini/settings.json       # `context.fileName` gains `AGENTS.md` (Gemini) — the rest is yours
├── .devin/rules/               # Generated (Devin Desktop) — do not edit
├── .devin/hooks.v1.json        # Guardrail hooks (Devin Desktop) — hand-written hooks are kept
├── .windsurf/rules/            # Generated legacy mirror of .devin/rules/ (transition period) — do not edit
├── .agents/skills/             # Generated (vendor-neutral skills: Codex, Devin, Antigravity, Gemini CLI, Cursor) — do not edit
├── .agents/rules/              # Generated (Antigravity) — do not edit
├── .agents/mcp_config.json     # Generated servers merged by name (Antigravity) — the rest is yours
├── .codex/agents/              # Generated (Codex subagents, TOML) — do not edit
└── .codex/config.toml          # Generated MCP block (Codex) — managed section only
```

Only `.bluetemberg/` is gitignored. Generated output is meant to be committed, so teammates and CI see exactly what the tools load and `sync --check` can verify it.

Every generated Markdown and TOML file carries that warning **in the file itself**, right after its frontmatter — rules, agents, skills (including those generated from commands and prompts), commands, Copilot prompts, Codex agents, marketplace plugin content, and the `copilot-instructions.md` copy of `AGENTS.md`. JSON outputs can't carry a comment, so `mcp.json` and the marketplace manifests are the exception (in `.mcp.json` and `.agents/mcp_config.json`, `llm/mcp-managed.json` records which servers are bluetemberg's):

```md
<!-- Generated by bluetemberg from rules/no-console-log.md. Do not edit — run `bluetemberg sync` after editing the source. -->
```

A `.gitignore` entry and a comment in this tree only help someone reading the repo root. The banner travels with the file, so an editor who opens `.claude/rules/x.md` directly — or an agent that greps into it — sees that edits there are disposable and where the real source is. This matters most in projects that **commit** their generated output so `sync --check` can verify parity in CI: generated and hand-authored markdown then sit side by side, otherwise indistinguishable.

When `claude-marketplace` or `agent-plugins` is in `platforms`, sync also generates:

```
.claude-plugin/
└── marketplace.json            # Root manifest listing all plugins
plugins/
└── <plugin-name>/              # One directory per plugin defined in marketplace.plugins
```

Official Bluetemberg plugin packs (frontend, fullstack, backend, devops) are served from [prototypdigital/claude-marketplace](https://github.com/prototypdigital/claude-marketplace), generated from [bluetemberg-packs](https://github.com/prototypdigital/bluetemberg-packs) content — add them with `/plugin marketplace add prototypdigital/claude-marketplace`. See [Marketplace](https://github.com/prototypdigital/bluetemberg/wiki/Marketplace).

## Sync

After editing anything in `llm/`, regenerate platform files:

```bash
npx bluetemberg sync
```

In a monorepo, sync is **recursive by default**: it finds every `bluetemberg.config.json` at or below the current directory and syncs each package against its own detected stacks. Pass `--no-recursive` to sync only the current directory.

Check mode for CI (exits 1 if out of sync):

```bash
npx bluetemberg sync --check
```

Add `--diff` to see _what_ drifted, not just how many files — a per-file unified diff (summary counts + `@@` hunks) under each out-of-sync path. It implies `--check`, honors `--silent`, and never changes counts or the exit code:

```bash
npx bluetemberg sync --check --diff
```

**Exit codes:** the CLI exits **1** if sync records **any** error (invalid `llm/hooks.json`, unknown MCP id, adapter failure, etc.), not only when `--check` finds drift. Use the exit code in CI, especially with `--silent`.

`--check` also reports generated files that no source produces any more (a deleted or renamed rule, or one a stack change filtered out) as `STALE:`, so CI never stays green over output the tools are still loading. Remove them with **`--prune`**:

```bash
npx bluetemberg sync --prune
```

`--prune` deletes only files that carry the generated-file banner. A hand-written file in a managed directory, or a JSON output (which can't carry a banner), is kept and listed; a dropped marketplace plugin whose files all carry the banner is removed whole. `--prune` is ignored with `--check`. See the wiki ([Commands](https://github.com/prototypdigital/bluetemberg/wiki/Commands), [Configuration](https://github.com/prototypdigital/bluetemberg/wiki/Configuration)) for exit codes, `.gitattributes`, and prune caveats.

## Platform support

| Platform        | Rules | Agents | Skills |
| --------------- | ----- | ------ | ------ |
| Cursor          | ✓     | ✓      | ✓      |
| Claude Code     | ✓     | ✓      | ✓      |
| GitHub Copilot  | ✓     | ✓      | ✓      |
| Gemini CLI ¹    | ✓ ¹   | —      | —      |
| Antigravity     | ✓     | —      | ✓      |
| Devin Desktop ³ | ✓     | —      | ✓      |
| OpenAI Codex    | ✓ ²   | ✓ ²    | ✓      |

Two more platform ids publish installable plugin bundles instead of configuring a tool: `claude-marketplace` (Claude Code plugins) and `agent-plugins` ([Agent Plugins 1.0](https://agent-plugins.org) bundles that VS Code, Copilot CLI, Codex and Cursor install). Both write into the same `plugins/<name>/` directories; see [Marketplace](#marketplace).

¹ `gemini` targets **Gemini CLI for Enterprise** (Gemini Code Assist Standard / Enterprise). Google stopped serving Gemini CLI to free and individual paid users on 2026-06-18 and replaced it with Antigravity CLI, so pick `antigravity` for those. Gemini CLI loads only the context files named by `context.fileName` and has no per-path rules, so sync adds `AGENTS.md` to `context.fileName` in `.gemini/settings.json` (leaving every other setting alone) and folds rules into the managed block in `AGENTS.md`, as for Codex. Agents and skills are not emitted for Gemini CLI.

² Codex has no per-file rule API — rules are folded into a managed block in `AGENTS.md`, which Codex reads natively. Only Codex and Gemini CLI get that block. Every other platform receives scoped rules through its own directory, and most of them also read `AGENTS.md`, so folding rules in for them would load each rule twice. Agents become per-file TOML under `.codex/agents/`, and skills go to the vendor-neutral `.agents/skills/`. See [the Codex mapping below](#how-sync-works).

³ Devin Desktop is the former Windsurf (renamed 2026-06-02). Use the platform id `devin`; `windsurf` is still accepted as an alias and behaves identically. Rules go to `.devin/rules/` and, for a transition period, are mirrored to the legacy `.windsurf/rules/` that Devin still reads — the mirror will be dropped in a later release. Skills go to `.agents/skills/`, which Devin shares with Codex, Antigravity, Gemini CLI and Cursor (written once). Devin deprecated workflows in favor of skills, so `llm/commands/` no longer emits `.windsurf/workflows/` and reaches Devin as generated skills in `.agents/skills/` instead; run `bluetemberg sync --prune` once to remove the old generated `.windsurf/workflows/` and `.windsurf/skills/` files. `Bash` [guardrails](#guardrails) compile to Devin hooks in `.devin/hooks.v1.json`.

## How sync works

| Source                 | Cursor                                                | Claude                                                     | Copilot                                                          | Gemini CLI                                            | Antigravity               | Devin Desktop                                 |
| ---------------------- | ----------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------------- | ----------------------------------------------------- | ------------------------- | --------------------------------------------- |
| `llm/rules/*.md`       | `.cursor/rules/*.mdc`                                 | `.claude/rules/*.md`                                       | `.github/instructions/*.instructions.md`                         | managed block in `AGENTS.md`                          | `.agents/rules/*.md`      | `.devin/rules/*.md` + `.windsurf/rules/*.md`² |
| `llm/agents/*.md`      | `.cursor/agents/*.md`                                 | `.claude/agents/*.md`                                      | `.github/agents/*.agent.md`                                      | —                                                     | —                         | —                                             |
| `llm/skills/*/` ⁵      | `.agents/skills/*/`, or none when Claude is enabled ⁵ | `.claude/skills/*/`                                        | `.github/skills/*/`                                              | `.agents/skills/*/`                                   | `.agents/skills/*/`       | `.agents/skills/*/`                           |
| `llm/mcp.json`         | `.cursor/mcp.json`                                    | `.mcp.json` (merged)                                       | `.mcp.json` (merged)                                             | —                                                     | `.agents/mcp_config.json` | —                                             |
| `llm/commands/*.md` ⁴  | as skills                                             | `.claude/skills/*/` + `.claude/commands/*.md` (deprecated) | `.github/skills/*/`                                              | `.agents/skills/*/`                                   | `.agents/skills/*/`       | `.agents/skills/*/`                           |
| `llm/prompts/*.md` ⁴   | as skills                                             | `.claude/skills/*/`                                        | `.github/skills/*/` + `.github/prompts/*.prompt.md` (deprecated) | `.agents/skills/*/`                                   | `.agents/skills/*/`       | `.agents/skills/*/`                           |
| `AGENTS.md`            | —                                                     | —                                                          | `.github/copilot-instructions.md`                                | read via `.gemini/settings.json` (`context.fileName`) | read natively             | —                                             |
| `llm/` (marketplace)   | —                                                     | `plugins/*/skills \| agents/`¹                             | —                                                                | —                                                     | —                         | —                                             |
| `llm/` (agent-plugins) | `plugins/*/skills/`¹                                  | —                                                          | `plugins/*/skills/` + `com.github.copilot/agents/`¹              | —                                                     | —                         | —                                             |

¹ Claude Code plugins have no native "rules" component, so the marketplace emitter converts each
rule into a `rule-{id}` skill — see [Marketplace](https://github.com/prototypdigital/bluetemberg/wiki/Marketplace).

² `.windsurf/rules/` is a transitional mirror for Devin builds that still read the legacy path; it will be dropped in a later release.

⁴ Every host has moved commands and prompt files into skills, so each `llm/commands/` and `llm/prompts/` file is also written as a generated `<name>/SKILL.md` to the platform's skills dir, with `disable-model-invocation: true` so it stays a `/name` the user runs (plus `triggers: [user]` for Devin and `agents/openai.yaml` for Codex, which ignore that field; Antigravity has no equivalent). The `.claude/commands/` and `.github/prompts/` outputs are deprecated: sync warns, and a later release stops writing them (they are still written as of 0.20.0, although the warning names 0.18.0). A real skill of the same name wins. See [Migrating commands and prompts](https://github.com/prototypdigital/bluetemberg/wiki/Writing-Skills#migrating-commands-and-prompts).

⁵ Skills are written to as few dirs as cover every host: `.claude/skills/` (Claude Code reads nothing else), `.github/skills/` (the only dir Copilot code review reads) and the vendor-neutral `.agents/skills/` for everyone else, written once. Cursor reads `.claude/skills/` and `.agents/skills/` and lists a name once, so it gets no dir of its own when Claude is enabled. VS Code and Copilot CLI read all three dirs, so with Copilot plus any other platform they list a skill twice. That is the price of keeping skills in Copilot code review. A skill limited to Cursor (pack or frontmatter `platforms`) goes to `.cursor/skills/` instead, the one dir no other host reads, so it never reaches Claude Code or Codex. Earlier versions also wrote `.cursor/skills/`; a `targets.skills.cursor` entry still pointing there means the default. Run `bluetemberg sync --prune` once to remove the old generated copies (sync prints a note while they are left; hand-written skills there are kept). A skill from a registry pack carries its pack name, version and integrity in `SKILL.md` `metadata`. See [Adapters](https://github.com/prototypdigital/bluetemberg/wiki/Adapters#skills-dirs-per-host).

Rules get platform-specific frontmatter transforms:

- **Cursor**: `scope: '**'` -> `alwaysApply: true`; otherwise `globs: [scope]`
- **Claude**: `paths: [scope]`
- **Copilot**: `applyTo: scope`
- **Gemini CLI**: none — rules are plain markdown in the `AGENTS.md` managed block, like Codex
- **Devin Desktop** and **Antigravity**: `scope: '**'` -> `trigger: always_on`; otherwise `trigger: glob`, `globs: scope`
- **OpenAI Codex**: none — Codex rules are plain markdown folded into `AGENTS.md` (see below)

Agents and skills keep their body unchanged. Sync adds the generated-file banner, changes the filename extension, and for Claude Code maps the abstract `tools` names in agent frontmatter to Claude's tool names. An agent whose name Claude Code rejects (it contains `:`, reserved for plugin namespacing, starts with `-`, or is longer than 256 characters) is not written to `.claude/agents/`, with a warning, because Claude Code would skip it silently.

**Claude Code and `AGENTS.md`:** Claude Code reads `AGENTS.md` natively (v2.1.277+), but only when there is no `CLAUDE.md`. Once a `CLAUDE.md` exists, `AGENTS.md` is ignored unless the `CLAUDE.md` imports it. That is why the scaffolded `CLAUDE.md` starts with `@AGENTS.md`, the pattern Anthropic recommends. `sync` warns when a root `CLAUDE.md`, `.claude/CLAUDE.md`, or `CLAUDE.local.md` would hide `AGENTS.md` this way. See [Architecture](https://github.com/prototypdigital/bluetemberg/wiki/Architecture#claude-code-and-agentsmd).

**OpenAI Codex** consumes config differently from the table above — it reads `AGENTS.md` natively and uses TOML config rather than per-file rule directories:

| Source                                  | Codex output                                                                |
| --------------------------------------- | --------------------------------------------------------------------------- |
| `llm/rules/*.md`                        | managed block in `AGENTS.md` (read natively — no per-rule files)            |
| `llm/agents/*.md`                       | `.codex/agents/*.toml` (markdown body → `developer_instructions`)           |
| `llm/skills/*/`                         | `.agents/skills/*/` (vendor-neutral; whole directory, format unchanged)     |
| `llm/commands/*.md`, `llm/prompts/*.md` | generated `.agents/skills/<name>/SKILL.md`, mentioned in Codex as `$name` ⁴ |
| `llm/mcp.json`                          | `[mcp_servers.*]` managed block in `.codex/config.toml`                     |

`AGENTS.md` and `.codex/config.toml` are edited in place via fenced managed blocks, so hand-authored content outside the markers is preserved. The same rules block serves Gemini CLI. When Copilot is also enabled, the block is stripped from its derived `copilot-instructions.md` (Copilot receives scoped rules through `.github/instructions/`). Codex subagents are limited to `name`, `description`, and `developer_instructions`; source-only fields like `tools` and `profiles` are not mapped.

**Monorepo and shared rule packs:** Add an `extends` field to `bluetemberg.config.json` to merge rules/agents/skills from additional source directories — relative paths (e.g. `"../../"` for the monorepo root) or npm package names (e.g. `"@company/ai-rules"`). Local files always take priority. An entry can be scoped to some platforms with `{ "path": "…", "platforms": ["claude"] }`, for example to publish every pack to `claude-marketplace` while `.claude/` gets only a few. See [Configuration](https://github.com/prototypdigital/bluetemberg/wiki/Configuration) for details.

**Programmatic API (unstable before 1.0):** `import { sync, loadConfig, shouldExitWithFailure } from 'bluetemberg'`. The CLI is the supported interface; exported functions and types may change in a minor release until 1.0. `sync()` returns a **Promise** (it may load optional `adapters`). Always **await** it, e.g. `const results = await sync(root, { config: loadConfig(root), prune: true });`. Use `shouldExitWithFailure(results, checkMode)` to mirror CLI exit semantics. Release notes for each version live in [CHANGELOG.md](CHANGELOG.md) (updated by Release Please). Breaking changes should use conventional commits—see [Contributing — Changelog and breaking changes](https://github.com/prototypdigital/bluetemberg/wiki/Contributing#changelog-and-breaking-changes).

## Guardrails

Rules are advice an assistant can skip. Guardrails are not: a guardrail is a declarative check that `sync` compiles into a hook the platform runs before the tool call, so a violating call is blocked.

```yaml
# llm/guardrails/conventional-branch-names.md frontmatter
trigger: EnterWorktree
check:
  field: name
  not_empty: true
  not_matches: '^claude/'
message: 'EnterWorktree requires a conventional branch name (type/description).'
```

Guardrails compile to Claude Code hooks in `.claude/settings.json`, to Cursor hooks in `.cursor/hooks.json` (for `PreToolUse` checks on `Bash`, which Cursor calls `Shell`), to GitHub Copilot hooks in `.github/hooks/bluetemberg-guardrails.json` (for `PreToolUse` checks on `Bash`; Copilot CLI, cloud agent and VS Code's Copilot harness), to Devin Desktop hooks in `.devin/hooks.v1.json` (for `PreToolUse` checks on `Bash`, which Devin calls `exec`), and to Codex hooks in a managed block in `.codex/config.toml` (for `PreToolUse` checks on `Bash`; Codex runs project hooks only after you trust them with `/hooks`). Other platforms don't run them yet. The `bluetemberg-guardrails-git` pack blocks auto-generated worktree branch names; `init --non-interactive` adds it, and in the interactive wizard you add it with `bluetemberg add bluetemberg-guardrails-git`. See [Guardrails](https://github.com/prototypdigital/bluetemberg/wiki/Guardrails).

## External sources

Pull rules from outside the npm pack registry — e.g. a community GitHub repo of `.cursorrules`/`.mdc` files — and Bluetemberg translates them into native frontmatter, caches them, and includes them on `sync`:

```bash
npx bluetemberg source add "github:PatrickJS/awesome-cursorrules#HEAD:rules"
npx bluetemberg sync
```

Sources are pinned in `llm/rule-sources.json` + `llm/rule-sources-lock.json` (commit both; run `bluetemberg source install` on a fresh clone) and are the lowest priority during sync, so your local rules always win. GitHub repos, PRPM packages, and cursor.directory plugins are all supported backends. See [Sources](https://github.com/prototypdigital/bluetemberg/wiki/Sources).

## Shared packs: versioned and verified

Everything above works on your own `llm/` alone. When the same content belongs in many repos, publish it as an npm pack instead of copying files between them. `llm/packages.json` lists packs with semver ranges, `llm/packages-lock.json` pins the exact versions and hashes, and sync merges pack content under your local files (a local file with the same name always wins).

|                         | Files copied between repos | Packs                                            |
| ----------------------- | -------------------------- | ------------------------------------------------ |
| Versioning              | git history                | semver ranges + lockfile                         |
| Integrity verification  | none                       | SHA-512 + ECDSA registry signature per pack      |
| Per-role filtering      | manual copy-paste          | profiles (role-matched defaults)                 |
| Teammate onboarding     | clone + copy files         | `init --non-interactive --profile X` + `install` |
| Zero-install onboarding | no                         | Claude Marketplace / Agent Plugins bundle        |
| Stack routing           | none                       | rules gated on the installed framework version   |

Profiles are **role-matched default selections** — not bundles. The wizard pre-selects the collections, agents, and skills most relevant to your role. You can add or remove anything. The value is that the content behind those selections is versioned, integrity-verified, and fetched from npm like an ESLint plugin.

**Supply-chain controls:** SHA-512 integrity and the npm registry's ECDSA signature verified on every install (the registry signs each tarball and Bluetemberg checks it against the registry's published keys; packs are not signed by their authors). Registry host is pinned — metadata cannot redirect downloads to an attacker-controlled host. Tarballs are size-capped and path-traversal-filtered on extraction, and pack and external-source content is scanned for leaked credentials, secret exfiltration (HTTP, DNS, `gh`, `git push`, markdown beacons), hidden Unicode text, and instructions to disable hooks before it lands, then re-scanned when the scanner gains rules. From 0.20.0, `add`, `install` and `update` also print a capability report: the guardrails, hook configs and skill scripts a pack brings, and what an update adds, changes or removes. See [SECURITY.md](SECURITY.md).

> **Frozen for now.** The distribution layer (`install`, `add`, `update`, profiles and catalog routing) and the [draft/promote loop](https://github.com/prototypdigital/bluetemberg/wiki/Drafts) get bug and security fixes only, no new features, until a client repository updates its packs on its own. New work goes into sync.

## Packs

Rules, agents, skills and guardrails ship as versioned npm packs from [bluetemberg-packs](https://github.com/prototypdigital/bluetemberg-packs). Browse all of them, with their profiles and stacks, in the **[pack browser](https://prototypdigital.github.io/bluetemberg-packs/)**. The wiki's [Profiles](https://github.com/prototypdigital/bluetemberg/wiki/Profiles) page shows what each profile pre-selects; `npx bluetemberg preview <profile>` prints the same list with current versions.

Git, Security and Docs rules and the docs-maintainer agent are pre-selected for every profile except Custom.

Packs that only work in one tool can name their platforms in the catalog (`["claude"]` for a pack that needs Claude Code hooks, as `bluetemberg-skills-pr-review-loop`, `bluetemberg-skills-session-retrospective` and `bluetemberg-agents-session-auditor` do). `init` preselects such a pack only when one of its platforms is selected, and `sync` writes it only for those platforms (Claude Code and Cursor configured → `.claude/` only). Packs that name no platforms go everywhere. See [Profiles → Platforms](https://github.com/prototypdigital/bluetemberg/wiki/Profiles#platforms).

After `init`, run `bluetemberg install` to download the packs listed in `llm/packages.json` into the local cache (`.bluetemberg/packs/`); `sync` merges them with your local `llm/` content. Use `bluetemberg install --dry-run` to preview what would be installed without writing anything to disk.

## Switching profile

`bluetemberg init` records the selected team profile under `profile` in `bluetemberg.config.json`. To change profile later without re-running the full init wizard:

```bash
npx bluetemberg switch-profile backend
```

The command is **non-destructive**:

- Adds the new profile's default agent and skill packages to `llm/packages.json` if missing.
- Never removes packages or touches your local `llm/` files.
- Reports official agent/skill packages that are outside the new profile's defaults so you can review and remove them manually (rule collections and third-party packs are never flagged).
- Updates `profile` in `bluetemberg.config.json`.

Run `bluetemberg install` and `npx bluetemberg sync` afterwards to download new packs and regenerate platform files.

## Managing packs

After init you can manage packs directly without touching `llm/packages.json` by hand:

```bash
npx bluetemberg install                          # download all packs listed in llm/packages.json
npx bluetemberg update                           # update all packs to latest matching semver range
npx bluetemberg update bluetemberg-rules-nextjs  # update a single pack
npx bluetemberg add bluetemberg-rules-nextjs     # add a new pack
npx bluetemberg remove bluetemberg-rules-nextjs  # remove a pack
npx bluetemberg list                             # show installed packs and resolved versions
```

Run `bluetemberg sync` after any change to regenerate platform files. See [Registry](https://github.com/prototypdigital/bluetemberg/wiki/Registry) for the manifest format, lockfile, and pack cache layout.

Packs can also come from a **private registry** — a private scope on npmjs.org, GitHub Packages, Verdaccio, Artifactory. Credentials are read from `.npmrc` or `NPM_TOKEN`/`NODE_AUTH_TOKEN` exactly as npm reads them, and are only ever sent to the host they are scoped to, over https. Registries that do not sign need an explicit opt-in:

```bash
NODE_AUTH_TOKEN=... npx bluetemberg install --skip-signature-verification
```

Signature verification stays mandatory for `registry.npmjs.org`. See [Private registries](https://github.com/prototypdigital/bluetemberg/wiki/Registry#private-registries).

## Stacks (version-aware routing)

A second routing axis orthogonal to profiles (role): **stacks** answer _what you build with_. Tag a rule or guardrail with a version range and sync delivers it **only where it's correct** — a Payload-2 rule never reaches a Payload-3 repo.

```yaml
# llm/rules/payload-rsc-admin.md frontmatter
stacks:
  payload: '>=3 <4'
```

```jsonc
// bluetemberg.config.json — declare or pin the project's stacks
{ "stacks": { "payload": "3.4.1", "nextjs": "auto" } }
```

`sync` detects the project's stacks (declared version → `node_modules` → lockfile → coerced `package.json` range), then hard-excludes rules, guardrails, agents, and skills whose range the detected version doesn't satisfy — listing what it filtered so you can audit it. Content with no `stacks:` is stack-agnostic and always applies, so projects that declare no stacks behave exactly as before.

Inspect detection and coverage — these have a `--json` twin for agents:

```bash
npx bluetemberg detect              # detected stacks, versions, confidence, gaps
npx bluetemberg coverage payload@3  # is there version-correct guidance for this stack?
npx bluetemberg why payload-v3      # why is this rule in (or out)? source, constraint, version matched
npx bluetemberg why --diff payload@4  # what an upgrade would add/remove, without writing anything
```

Or expose the same model to an agent as MCP tools (`bluetemberg_detect_stacks`, `bluetemberg_query_coverage`, `bluetemberg_list_stacks`, `bluetemberg_why`, `bluetemberg_org_histogram`) — read-only, over stdio:

```bash
npx bluetemberg mcp serve
```

Maintainers can scan several repos at once to see which `(stack, version)` eras are worth authoring rules for — a read-only usage histogram ranked by coverage gaps. Scan local clones, or read manifests straight from a GitHub org over the API (no cloning) with a `GITHUB_TOKEN`/`GH_TOKEN` in your environment:

```bash
npx bluetemberg scan-org ../app-a ../app-b               # local clones
npx bluetemberg scan-org --org acme --json               # every repo in the acme org
npx bluetemberg scan-org --repos acme/app,acme/web       # specific repos
```

And keep the ranges themselves honest — flag ranges that would silently apply to majors nobody checked, and find every rule pinned to a version:

```bash
npx bluetemberg stacks lint                  # open-ended ranges, ranges past the latest major
npx bluetemberg stacks list payload@3        # every rule declaring a range that admits Payload 3
```

Found a gap? From 0.20.0 an agent can draft a rule, skill or agent for it, grounded in your code and cited primary docs. The draft stays in the gitignored `.bluetemberg/drafts/` and is never synced. Only a human at a terminal can promote it into `llm/`, and `draft pr` stages a promoted draft as a contribution branch in a local bluetemberg-packs checkout (it never commits or pushes):

```bash
npx bluetemberg draft brief payload@4.0.1                             # read-only gap brief for the agent
npx bluetemberg draft new payload@4.0.1 --name payload-4-jobs-queue   # skeleton + gap brief
npx bluetemberg draft check payload-4-jobs-queue                      # agent loops until OK
npx bluetemberg draft promote payload-4-jobs-queue --reviewed-by you  # human only: review, type the name
```

From 0.20.0, pack maintainers can run the same content scan `install` uses on local directories, for example in the packs repo's CI: `npx bluetemberg scan packages/*` (`--strict` fails on warnings too).

See [Configuration](https://github.com/prototypdigital/bluetemberg/wiki/Configuration#stacks), [Writing Rules](https://github.com/prototypdigital/bluetemberg/wiki/Writing-Rules), and [Commands](https://github.com/prototypdigital/bluetemberg/wiki/Commands) for the full model.

## Marketplace

Add `"claude-marketplace"` to `platforms` and define plugins in `bluetemberg.config.json` to emit installable Claude Code plugin bundles:

```json
{
  "platforms": ["claude", "claude-marketplace"],
  "marketplace": {
    "remote": "your-org/claude-marketplace",
    "plugins": [
      { "name": "frontend", "displayName": "Frontend Developer", "profiles": ["frontend"] },
      {
        "name": "fullstack",
        "displayName": "Full-Stack Developer",
        "profiles": ["frontend", "backend", "fullstack"]
      },
      { "name": "backend", "displayName": "Backend Developer", "profiles": ["backend"] },
      { "name": "devops", "displayName": "DevOps Engineer", "profiles": ["devops", "pure-infra"] }
    ]
  }
}
```

Each plugin bundles only the skills and agents whose `profiles` frontmatter (or preset tags) overlap with the plugin's `profiles` list. Skills and agents with no profile are included everywhere.

When `remote` is set, `bluetemberg sync` writes `extraKnownMarketplaces` and `enabledPlugins` to `.claude/settings.json` — Claude Code then auto-prompts teammates to install the relevant plugin when they open the project. **Teammates need no local bluetemberg install.**

### Agent Plugins bundles

Add `"agent-plugins"` to `platforms` (alone or next to `"claude-marketplace"`) to make each `plugins/<name>/` directory an [Agent Plugins 1.0](https://agent-plugins.org) bundle as well: a root `plugin.json` that passes the spec's schema, the shared `skills/` (rules included as `rule-{id}` skills), agents under `com.github.copilot/agents/`, and `digital.prototyp.bluetemberg/bundle-lock.json` with the lockfile entries of the packs it was built from and a SHA-256 digest of every file. The spec leaves integrity to a future version, so the lock sits in bluetemberg's own extension directory, where it can't affect spec validation. It uses the same `marketplace` config (plugins, profiles, stacks, owner, remote).

Hosts install these through a marketplace, not by finding them in the project: Copilot CLI and Codex read the generated `.claude-plugin/marketplace.json` (`copilot plugin marketplace add <repo>`, `codex plugin marketplace add <repo>`), and VS Code uses Copilot's plugin settings. Hosts cache installed plugins, so reinstall after a sync. See [Marketplace — Agent Plugins bundles](https://github.com/prototypdigital/bluetemberg/wiki/Marketplace#agent-plugins-bundles).

See [docs/wiki/Marketplace.md](docs/wiki/Marketplace.md) for the full setup guide.

### Org rollout (managed settings)

From 0.20.0, to install the marketplace for a whole organization rather than per repository, generate org policy files and have an admin deploy them:

```bash
npx bluetemberg managed-settings --ref v1.4.0 --out managed-settings
```

This writes `claude-code/managed-settings.json` (Claude Code), `github-copilot/managed-settings.json` (GitHub Copilot) and a `README.md` that says where each one goes on macOS, Linux and Windows. Each file registers the marketplace from `marketplace.remote` and force-enables its plugins. Add `--strict` to block every other marketplace and `--mcp-allowlist` to allow only the project's MCP servers (`llm/mcp.json` and `.mcp.json`). `sync` never writes these files, and the command refuses to run without a configured marketplace. Neither host pins plugin versions, so the marketplace `ref` is the pin; with `agent-plugins` on, the command refuses when the bundle locks have drifted from `packages-lock.json` (with Claude bundles alone it warns that it could not check). It refuses an `--out` that would write to a host's live policy path, `~/.claude`, through a symlink, or over a file it did not generate. See [Org rollout](https://github.com/prototypdigital/bluetemberg/wiki/Org-Rollout).

Add `--telemetry-endpoint https://otel.example.com` to also point each host's own OpenTelemetry exporter at your collector. It's opt-in. Prompts, responses and tool content stay off, and are locked off by policy. Every metric and event gets labels naming the marketplace and pack set, so dashboards can compare agent behaviour across rule versions. bluetemberg sends nothing itself and writes no credentials. See [Telemetry](https://github.com/prototypdigital/bluetemberg/wiki/Telemetry).

## Uninstall

```bash
npx bluetemberg uninstall --dry-run   # list what would be removed or edited
npx bluetemberg uninstall             # show the plan, confirm, remove (--yes to skip the prompt)
npm uninstall bluetemberg
```

`uninstall` deletes every generated file, `bluetemberg.config.json`, `.bluetemberg/` and the state files under `llm/` (`packages.json` and its lock, `mcp.json`, `mcp-managed.json`, the rule-sources files). It takes bluetemberg's own entries out of shared files and leaves everything else in them: managed MCP servers from `.mcp.json`, the synced hooks and marketplace keys from `.claude/settings.json`, the generated guardrail entries from `.cursor/hooks.json`, `.github/hooks/bluetemberg-guardrails.json` and `.devin/hooks.v1.json`, `AGENTS.md` from `.gemini/settings.json`, the managed blocks from `AGENTS.md` and `.codex/config.toml`, and the `.bluetemberg/` line from `.gitignore` (the `.npmrc` line stays).

It keeps what you wrote: your own sources under `llm/` (rules, agents, skills, commands, prompts, hooks), and the `AGENTS.md`, `CLAUDE.md` and GitHub files `init` scaffolded. The dry run performs the real procedure on a temporary copy, so its list is exactly what a real run changes. Commit first if you want an easy undo.

## Eject

```bash
npx bluetemberg eject --dry-run   # list what would be removed or edited
npx bluetemberg eject             # show the plan, confirm, eject (--yes to skip the prompt)
npm uninstall bluetemberg
```

`eject` is the other way out: it keeps every generated file and drops bluetemberg, so the project keeps working in every AI tool as plain files your team owns. It strips the "Generated by bluetemberg" banner from every generated rule, agent, skill, command and prompt (the rest of each file is unchanged), removes the managed-block markers from `AGENTS.md` and `.codex/config.toml` while keeping what they fenced, and deletes `bluetemberg.config.json`, `.bluetemberg/`, the `.bluetemberg/` line in `.gitignore` (the `.npmrc` line stays) and the same state files under `llm/` as `uninstall`, including the `mcp-managed.json` ownership record.

Managed JSON entries stay as ordinary config: MCP servers in `.mcp.json`, hooks and marketplace keys in `.claude/settings.json`, `AGENTS.md` in `.gemini/settings.json`. Guardrail hooks are self-contained `bash -c` scripts that never call bluetemberg, so they keep enforcing. Your sources under `llm/` are kept, but nothing syncs them any more: edit the generated files directly from now on, or delete `llm/` once you no longer want it. Remove any `package.json` scripts that call bluetemberg. The dry run works like uninstall's, on a temporary copy.

## Documentation

See the [Wiki](https://github.com/prototypdigital/bluetemberg/wiki) for full documentation:

- [Why Bluetemberg](https://github.com/prototypdigital/bluetemberg/wiki/Why)
- [Quickstart](https://github.com/prototypdigital/bluetemberg/wiki/Quickstart)
- [Installation](https://github.com/prototypdigital/bluetemberg/wiki/Installation)
- [Commands](https://github.com/prototypdigital/bluetemberg/wiki/Commands)
- [Configuration](https://github.com/prototypdigital/bluetemberg/wiki/Configuration)
- [Profiles](https://github.com/prototypdigital/bluetemberg/wiki/Profiles)
- [Marketplace](https://github.com/prototypdigital/bluetemberg/wiki/Marketplace)
- [Org Rollout](https://github.com/prototypdigital/bluetemberg/wiki/Org-Rollout)
- [Telemetry](https://github.com/prototypdigital/bluetemberg/wiki/Telemetry)
- [Writing Rules](https://github.com/prototypdigital/bluetemberg/wiki/Writing-Rules)
- [Writing Agents](https://github.com/prototypdigital/bluetemberg/wiki/Writing-Agents)
- [Writing Skills](https://github.com/prototypdigital/bluetemberg/wiki/Writing-Skills)
- [Writing Hooks](https://github.com/prototypdigital/bluetemberg/wiki/Writing-Hooks)
- [Writing Commands](https://github.com/prototypdigital/bluetemberg/wiki/Writing-Commands)
- [Writing Prompts](https://github.com/prototypdigital/bluetemberg/wiki/Writing-Prompts)
- [Adapters](https://github.com/prototypdigital/bluetemberg/wiki/Adapters)
- [Architecture](https://github.com/prototypdigital/bluetemberg/wiki/Architecture)
- [Consumer Setup](https://github.com/prototypdigital/bluetemberg/wiki/Consumer-Setup)
- [Stacks & Versioning](https://github.com/prototypdigital/bluetemberg/wiki/Stacks)
- [Drafts (create-loop)](https://github.com/prototypdigital/bluetemberg/wiki/Drafts)
- [Guardrails](https://github.com/prototypdigital/bluetemberg/wiki/Guardrails)
- [Registry](https://github.com/prototypdigital/bluetemberg/wiki/Registry)
- [External Sources](https://github.com/prototypdigital/bluetemberg/wiki/Sources)
- [Contributing](https://github.com/prototypdigital/bluetemberg/wiki/Contributing)

## Development

```bash
git clone https://github.com/prototypdigital/bluetemberg.git
cd bluetemberg
npm install
npm run build
npm test
```

The checked-in CLI invokes `dist/` (`init`, catalogs, **`--help --json`**): keep **`npm run build`** up to date locally.

See [Contributing](https://github.com/prototypdigital/bluetemberg/wiki/Contributing) for commit conventions and release process.

## Maintainer

Bluetemberg is written and maintained by
[Josip Ravas](https://github.com/jravas) — DevOps & Architecture Lead at
PROTOTYP.

Issues and pull requests welcome. For anything security-related, see
[SECURITY.md](./SECURITY.md).

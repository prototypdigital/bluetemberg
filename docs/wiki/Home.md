# Bluetemberg

One `llm/` folder for your AI coding rules, agents, skills and guardrails, emitted as `AGENTS.md` plus native config for Cursor, Claude Code, GitHub Copilot, Gemini CLI (Enterprise), Antigravity CLI, Devin Desktop (formerly Windsurf), and OpenAI Codex, with a CI check (`sync --check`) that fails when the generated files drift.

## What is Bluetemberg?

Bluetemberg is an open-source CLI (published on npm as `bluetemberg`, MIT). You keep rules, agents, skills, guardrails and MCP servers as plain Markdown and JSON in `llm/`. `bluetemberg sync` writes each of them in the format every tool reads, with the native config around it (path scoping, MCP servers, guardrail hooks, Codex TOML agents), and `bluetemberg sync --check` in CI fails the build when a generated file was hand-edited, is missing, or outlived its source.

Rules are self-contained Markdown files — the AI reads them directly, no cross-file dependencies.

Content that belongs in many repos can also come from versioned npm packs: `install` verifies each pack's SHA-512 integrity and npm registry signature, profiles preselect packs by role, and rules can be gated on the detected stack version. Your own `llm/` always wins over a pack.

> **Frozen for now.** The distribution layer (`install`, `add`, `update`, profiles and catalog routing) and the [draft/promote loop](Drafts) get bug and security fixes only, no new features, until a client repository updates its packs on its own. New work goes into sync.

If you're wondering why this exists or how it's different from maintaining platform configs by hand, start with [Why Bluetemberg](Why). To try it on a project, follow the [Quickstart](Quickstart): four commands, about five minutes.

## Quick links

- [Why Bluetemberg](Why) — one source for every tool, and what packs add when content travels between repos
- [Quickstart](Quickstart) — the shortest working install on an existing project, with the expected output
- [Installation](Installation) — install from public npm (no auth or registry config)
- [Commands](Commands) — full CLI reference
- [Configuration](Configuration) — `bluetemberg.config.json` schema
- [Profiles](Profiles) — team profiles and what each one includes
- [Stacks & Versioning](Stacks) — version-aware routing, detection, and the versioning strategy
- [Drafts](Drafts) — the human-gated create-loop: gap → grounded draft → check → human promote
- [Writing Rules](Writing-Rules) — how to write vendor-neutral rules
- [Writing Agents](Writing-Agents) — agent definition format
- [Writing Skills](Writing-Skills) — SKILL.md format
- [Writing Hooks](Writing-Hooks) — Cursor `hooks.json` and Claude Code `hooks.claude.json` in `llm/`
- [Marketplace](Marketplace) — Claude Code plugin output for zero-install onboarding
- [Org Rollout](Org-Rollout) — managed-settings files that install the marketplace org-wide (Claude Code, Copilot)
- [Telemetry](Telemetry) — opt-in OpenTelemetry export to your own collector, with pack attribution
- [Guardrails](Guardrails) — declarative checks enforced as platform-native hooks
- [Writing Commands](Writing-Commands) — slash commands in `llm/commands/`, synced as skills
- [Writing Prompts](Writing-Prompts) — prompt files in `llm/prompts/`, synced as skills
- [Architecture](Architecture) — how the sync engine works
- [Adapters](Adapters) — sync extensions, platform gates, roadmap
- [Consumer Setup](Consumer-Setup) — set up a downstream project
- [Registry](Registry) — install community & official packs (official packs live in [bluetemberg-packs](https://github.com/prototypdigital/bluetemberg-packs))
- [Sources](Sources) — pull rules from GitHub, PRPM, or cursor.directory and translate them to native format
- [Contributing](Contributing) — dev setup, adding packs, and release process



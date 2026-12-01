# Why Bluetemberg

One `llm/` folder for your AI coding rules, emitted to every tool your team uses, with a CI check that fails when the generated files drift.

## One source, every tool

A team rarely uses one AI coding tool. One developer is in Cursor, another in Claude Code, review runs through Copilot, someone tries Codex. Each reads its own files: `.cursor/rules/*.mdc` with `globs`, `.claude/rules/` with `paths`, `.github/instructions/` with `applyTo`, `.codex/agents/*.toml`, hooks in four different JSON shapes. Kept by hand, those copies drift within weeks, and nobody notices until an assistant follows a rule that was fixed somewhere else.

Bluetemberg keeps one source, `llm/`, in plain Markdown and JSON. `bluetemberg sync` writes every tool's files from it, translating path scopes and frontmatter, and `bluetemberg sync --check` in CI exits 1 when a generated file was hand-edited, is missing, or outlived its source. The source is reviewed in pull requests like any other code; the generated files are committed so everyone can see exactly what each tool loads.

## When content has to travel between repos

A team's AI coding rules usually start as a file someone wrote once. Then they spread: copied into a second repo, edited there, pasted into a third. Six months later there are five versions, nobody knows which is current, and a rule written for Payload 2 is quietly steering an agent in a Payload 3 codebase. Nothing says which copy is right, nothing checks that a copy was not altered on the way in, and nothing stops the wrong one from loading.

That is a distribution problem, and Bluetemberg's answer is optional. The fix is the one every other kind of shared code already uses: publish the content as a versioned package, pin it, verify it on install, and let the consumer decide what applies to them.

## What you get

- **Versioning.** Rules, agents, skills and guardrails are npm packages. `llm/packages.json` holds semver ranges; `llm/packages-lock.json` holds the exact versions. `bluetemberg update` moves them on purpose, never by accident.
- **Integrity.** Every pack is checked against its SHA-512 hash on download, and the registry's ECDSA signature is verified against the registry's published keys. Tarballs are size-capped and path-traversal-filtered. Pack and external-source content is scanned for credential leaks, exfiltration and hook-disabling instructions before it lands, and from 0.20.0 `add`, `install` and `update` print a capability report: the guardrails, hook configs and skill scripts a pack brings, and what an update changes. The lockfile records the signing key id.
- **Routing by role.** A profile (frontend, backend, devops, …) preselects the packs that fit the role. Those are defaults, not bundles: add or remove anything.
- **Routing by stack version.** A rule tagged `stacks: { payload: '>=3 <4' }` is delivered only where the detected version satisfies it. This one is a hard exclusion, and sync lists every file it withheld so you can audit it; `bluetemberg why <rule>` explains any single decision.
- **Routing by tool.** A pack that only works in one tool (a reviewer driven by Claude Code hooks) says so, and is neither preselected nor synced for the platforms it can't run on.
- **Guardrails.** Declarative checks compiled into hooks the tool enforces, for the rules an assistant must not be able to skip.
- **Integrity, precisely.** The signature Bluetemberg checks is the npm registry's ECDSA signature over the tarball, verified against the registry's published keys. It proves the registry served the tarball it published; it is not a signature by the pack's author.

> **Frozen for now.** The distribution layer (`install`, `add`, `update`, profiles and catalog routing) and the [draft/promote loop](Drafts) get bug and security fixes only, no new features, until a client repository updates its packs on its own. New work goes into sync.

## "But everything is converging on AGENTS.md."

Good, and Bluetemberg writes it. `AGENTS.md` is one always-on file. Path-scoped rules, subagents, skills, MCP servers and hooks still live in each tool's own directory and format, so a shared `AGENTS.md` covers the part every tool agrees on and leaves the rest to copy-paste. Sync emits all of it from one source, folds rules into `AGENTS.md` only for the tools that read nothing else (Codex, Gemini CLI), and `sync --check` keeps the copies honest. For content shared across repos, packs add what a file cannot: a version, a hash, a per-role selection, and a way to keep a Payload 2 rule out of a Payload 3 repo.

## What lands in your repo stays yours

Installed content is written into your repository as plain Markdown. You can read it, diff it in a pull request, and override any file by putting one with the same name under `llm/`. Local files always win over packs. If you stop using Bluetemberg, the files remain useful; nothing in them depends on the engine.

Rules are self-contained on purpose. Each file is a complete document the AI reads directly, with no cross-references to chase. That keeps them reliable across tools and easy to reason about.

External sources (`bluetemberg source add`) follow the same discipline: a community rule set is pinned to an exact version in a committed lockfile, translated into your tree, and loses to your local rules on a name clash. It is a way to seed content you then own, not a live dependency that can shift underneath you.

## Kickoff and maintenance

`init` is the kickoff: pick the tools you use (and a profile, if you want starter packs), and it writes the config, `AGENTS.md`, `CLAUDE.md` and the `llm/` folder. `install` fetches and verifies packs, when you use them. `sync` is the maintenance loop: regenerate every tool's files from the source of truth, and in CI, `sync --check` fails the build when a generated file drifts from its source or outlives it.

## What Bluetemberg does not do

- It does not run or evaluate your rules. It distributes and transforms them.
- It does not touch your CI/CD pipeline. `init` scaffolds repository files such as Dependabot and templates, never workflows.
- It does not phone home. `sync`, `why`, `detect`, `coverage`, `stacks list` and `uninstall` work offline. Commands that fetch packs, keys or catalogs go online: `add`, `install`, `update`, `search`, `verify`, `preview`, `source`, `draft brief`/`new`, `scan-org`, and `stacks lint` unless `--offline`. bluetemberg sends no telemetry itself; [managed-settings](Telemetry) can point your tools' own exporters at your collector, opt-in.
- It does not lock you in. The source and the output are Markdown you own, and `bluetemberg eject` keeps the generated files as plain files without the engine (`uninstall` removes them instead).
- It does not decide what good rules are. The official packs are a starting point; replace any of them.

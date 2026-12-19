# Agents

Instructions for AI coding agents working in this repository.

## Project record

This file is the persistent project record for agent-kit. Chat history is not project memory. Read **Overview** and **Current focus** first; read other sections when the task needs them (e.g. **Commands** before run/test work, **Architecture** before large refactors).

When you learn or change durable project facts (stack, architecture, decisions, deferrals, focus), update the matching section here. Append to Decisions and Deferred; rewrite Current focus when it shifts.

## Workflow

- Confirm scope before large refactors or new dependencies.
- Match existing patterns in the codebase; read surrounding code before editing.
- Run relevant tests or lint after substantive changes when applicable.

## Code changes

- Minimize diff scope; avoid unrelated edits.
- Preserve existing naming, types, and abstractions unless change is required.
- Add comments only for non-obvious logic.

## Boundaries

**Do:**

- Always use read-only git commands when you need repository state — e.g. `git status`, `git diff`, `git log`, `git show`.
- Always update this file when durable project facts change.
- Always ask the user to run builds manually when a build is needed.
- Always use `gh` only for read-only PR review when needed — e.g. `gh pr view`, `gh pr diff`, `gh pr checks`.
- Always stop and report when an approach fails; wait for the user's explicit approval before retrying or trying another approach.

**Do not:**

- Never run write git commands unless the user explicitly asks — includes `commit`, `push`, `tag`, `reset`, `rebase`, and other operations that mutate repository state.
- Never open pull requests unless the user explicitly asks.
- Never use `gh` for write, push, edit, or change actions — includes `gh pr create`, `gh pr merge`, `gh issue create`, and similar mutating commands; always ask the user to run them and hand over the exact command.
- Never run build commands yourself — e.g. `npm run build`, `flutter build`, `make`, `cargo build`, or equivalent; the user runs builds manually.
- Never run Docker build commands yourself — e.g. `docker build`, `docker compose build`; the user runs Docker builds manually.
- Never run database migrations yourself — e.g. `php artisan migrate`, `prisma migrate`, `pnpm db migrate`, `rails db:migrate`, or equivalent; always ask the user to run migrations, including on local environments.
- Never retry, loop, or switch to an alternative approach after a failure without the user's approval.
- Never rely on conversation history for project facts — read and update this file instead.
- Never remove or overwrite project-record entries without reason.

## Verification

Before finishing, ensure changed behavior is covered by existing tests or manual steps documented in this file.

## Overview

A personal, reusable kit of AI-agent tooling — skills, commands, and optional rules — portable across Cursor, Claude Code, and other agents that consume the same files. Built for daily personal use first; public because it may help others.

## Current focus

v2 source skill, the create-ignore-files and security skills, and the `commit-message` and `refine-prompt` commands shipped. Workflows are commands, not subagents. Next work is the Deferred list: migrating commands to manual-only skills, MCP templates, tighter engineering rules, review/verify/retro skills, stack add-ons, and a Node installer. Commit-message as a skill is still an Open decision.

## Stack

| Layer      | Choice | Notes |
| ---------- | ------ | ----- |
| Language   | Markdown | Skills and commands are markdown; no application runtime |
| Framework  | — | — |
| Database   | — | — |
| Hosting    | GitHub | Public repo; skills CLI clones from default branch |

## Repository layout

```
agent-kit/
├── README.md
├── docs/
│   ├── source/
│   │   └── README.md
│   ├── create-ignore-files/
│   │   └── README.md
│   ├── security/
│   │   └── README.md
│   ├── commit-message/
│   │   └── README.md
│   ├── refine-prompt/
│   │   └── README.md
│   └── engineering-standards/
│       └── README.md
├── LICENSE
├── AGENTS.md
├── skills/
│   ├── source/
│   │   ├── SKILL.md
│   │   └── templates/
│   ├── create-ignore-files/
│   │   └── SKILL.md
│   └── security/
│       └── SKILL.md
├── commands/
│   ├── commit-message.md
│   └── refine-prompt.md
└── rules/
    └── engineering/
        ├── principles.mdc
        ├── code-quality.mdc
        ├── testing.mdc
        ├── safety.mdc
        └── communication.mdc
```

`skills/` at root is the skills CLI container directory. Only files named `SKILL.md` are discoverable; `commands/*.md` and `rules/**/*.mdc` stay invisible to the CLI.

## Commands

| Task    | Command |
| ------- | ------- |
| Install | `npx skills add manu-kaushik/agent-kit --skill source`, `--skill create-ignore-files`, or `--skill security` |
| Dev     | — |
| Test    | `npx skills add manu-kaushik/agent-kit --list` (expect `source`, `create-ignore-files`, and `security`) |
| Lint    | — |
| Build   | — |

`commit-message` and `refine-prompt` are manual copies to your agent's commands directory (e.g. `~/.cursor/commands/`, `~/.claude/commands/`).

Engineering standards are a manual copy of the chosen files in `rules/engineering/` into a project's `.cursor/rules/`, or of their bullets into `AGENTS.md` after the project-specific marker. They are not applied in this repo.

## Configuration

No env vars or secrets. Skills CLI: `npx skills add manu-kaushik/agent-kit --skill source`, `--skill create-ignore-files`, or `--skill security` (no `-g` flag — not supported). Manual paths include `~/.cursor/skills/`, `~/.claude/skills/`, and equivalent paths for Codex and other supported agents.

This repo uses **AGENTS.md** only

## Architecture

The source skill has three commands; in a target project, `SOURCE.md` is always in scope. Flags `--agents` or `--claude`:

| Command | Writes? | Purpose |
| ------- | ------- | ------- |
| `init` | Yes | Bootstrap SOURCE + one guidance file (detect tool if no flag); copy project facts from an existing AGENTS.md or CLAUDE.md into empty SOURCE sections |
| `check` | No | Read-only OK / stale / missing / shape / duplicated report |
| `refresh` | Yes | Conservative reconcile from repo; rewrite a long Current focus to one paragraph; remove a completed Deferred item or a resolved Open decisions item; sync Boundaries |

For both guidance files, run `init --agents` and `init --claude` separately.

Three skills, one directory each under `skills/`: `source`, `create-ignore-files`, and `security`. Do not reintroduce an `agents/` + `claude/` split — two `SKILL.md` copies of the same name would publish as two skills.

## Conventions

- Conventional Commits
- Skill frontmatter includes `disable-model-invocation: true` when the skill must only run on explicit `/` invocation
- Relative links inside a skill stay relative to that skill directory
- A future installer is a flat map of source directory names and needs both `install.sh` and `install.ps1`. The Claude plugin marketplace schema is unconfirmed.

## Constraints

- MIT license
- Ships the `source`, `create-ignore-files`, and `security` skills, the `commit-message` and `refine-prompt` commands, and optional engineering rules — no subagents, installers, or plugin manifests
- Distribution: skills CLI / `npx skills add manu-kaushik/agent-kit --skill source`, `--skill create-ignore-files`, or `--skill security`
- One `SKILL.md` per skill name. Do not add a second copy of the same skill.

## External services

- GitHub — source of truth and install source for the skills CLI
- skills.sh / `npx skills` — discovery and install; search ranking is telemetry-driven and not a goal for this repo

## Decisions

- **Single `skills/` tree** — one copy of each skill at repo root so the skills CLI does not publish duplicate skill names.
- **Source skill commands** — `/source init` (bootstrap), `/source check` (read-only report), `/source refresh` (conservative reconcile). Flags `--agents` / `--claude` optional.
- **Boundaries sync on init/refresh** — default Do/Do not blocks live between `<!-- source: boundaries-default -->` markers; preserved project-specific additions after `<!-- Project-specific additions below -->`.
- **Single SOURCE.md intro** — marker plus one paragraph under `# Source`; normalize on init/refresh.
- **Reading SOURCE.md** — AGENTS.md template: Current focus + Overview first; other sections on demand.
- **v1 distribution via skills CLI only** — no custom installer or Claude plugin marketplace yet; commands remain a documented manual copy.
- **OSS baseline** — MIT + README only; skip CONTRIBUTING, CODE_OF_CONDUCT, issue templates, and CI until an external contributor opens an issue.
- **No versioning for v1** — track `main` only; users re-run `npx skills update`. Tag only if a skill behavior change would break existing dependents.
- **GitHub topics** — `agent-skills`, `claude-code`, `cursor`, `ai-agents`. Description: "A personal, reusable kit of AI-agent tooling — skills and commands, portable across tools."
- **Skills CLI install** — `npx skills add manu-kaushik/agent-kit --skill source` only; `-g` is not supported (verified).
- **agent-kit repo guidance** — `AGENTS.md` only; no root `CLAUDE.md` (Cursor workflow for this repo).
- **SOURCE section shape** — Current focus is one paragraph (refresh rewrites it when longer). Deferred and Open decisions are one line each; refresh removes a line only when the work is done or the question is resolved, and a resolved question is appended to Decisions first. Decisions stay append-only; supersede with a new bullet that names the old one. `check` reports Shape separately. No second progress file and no character cap. The section map lives in the source skill and the AGENTS.md template. Init copies that template only when AGENTS.md is missing; refresh syncs the Boundaries block and leaves the rest of an installed AGENTS.md alone.
- **Facts copied from existing guidance** — init and refresh read an existing AGENTS.md and CLAUDE.md and copy project facts into empty SOURCE sections. Workflow, boundaries, and the guidance files stay, including the copied paragraphs. The summary names what was copied so those paragraphs can be removed by hand. When the two files disagree, the section stays `<!-- TODO: confirm -->`.
- **Engineering standards are optional** — five rules in `rules/engineering/` (principles, code quality, testing, safety, communication), each `alwaysApply: false`. Copy the ones a project needs. They are not part of `/source init` and not installed by the skills CLI. Boundaries stay in the source skill. This repo does not install them into its own `.cursor/rules/`.
- **create-ignore-files skill** — `/create-ignore-files` writes a marked `.cursorignore` block for secrets and stack build or vendor folders. It does not repeat Cursor defaults (`.env*`, `node_modules/`, lockfiles). `!**/.env.example`, `!**/.env.sample`, and `!**/.env.template` stay visible. It does not edit `.gitignore`, and `/source init` does not run it. Supersedes the single-skill limit in the older v1 constraint.
- **create-ignore-files covers other tools** — the same secrets and stack folders are written to Claude Code (`Read` deny rules in `.claude/settings.json`), Codex (a permission-profile deny table, skipped when `sandbox_mode` is set), Windsurf (`.codeiumignore`), Cline (`.clineignore`), Gemini CLI (`.geminiignore`), Antigravity (`.antigravityignore`), and `.aiexclude`. `.claudeignore` is not created. Amp is skipped because it has no ignore file. Supersedes the Cursor-only ignore decision above.
- **Skills CLI install includes create-ignore-files** — `npx skills add manu-kaushik/agent-kit --skill source` or `--skill create-ignore-files`. `-g` is still not supported. Supersedes the source-only install decision above.
- **One Project context** — init adds the source-of-truth marker to an existing Project context section. It prepends the pointer file only when that section is missing, so a templated guidance file does not get a second one.
- **No subagents** — `code-reviewer`, `docs-keeper`, and `board-triage` are dropped in favor of commands. The subagent file-shape convention is removed with them. Supersedes the Deferred subagents item.
- **refine-prompt command** — `/refine-prompt <request>` reads `SOURCE.md` and the related code, read-only, then prints a one-line goal plus constraint bullets in a code block and stops. It calls a mechanism "existing" only when it found one in the repo, and it never starts the work.
- **Security skill** — `/security init`, `search`, `fix`, and `snooze`. State lives in `.agents/security.json` (interval, default 7 days; last search; snooze; open counts), never `SECURITY.md`, which GitHub reserves for disclosure policy. `init` writes a `<!-- security: reminder -->` block into AGENTS.md and/or CLAUDE.md, so any agent reminds once per chat when a scan is due, and asks to recreate the file or remove the block when the file is missing. `search` runs each ecosystem's own auditor (including `dotnet list package --vulnerable`) plus OSV-Scanner when installed, lists uncovered lockfiles with an OSV-Scanner install suggestion, and never installs tools. No account-based scanners such as Snyk. `fix` applies non-breaking upgrades after one approval, asks separately for each major upgrade, runs tests, and never builds, commits, or edits `.gitignore`.
- **Security skill is model-invocable** — it omits `disable-model-invocation` so the agent can load it when the user accepts the reminder. Its description limits use to `/security` commands or an accepted reminder. Exception to the frontmatter convention.
- **create-ignore-files writes only for the user's tools** — tools named after the command are used as-is. Otherwise the skill detects tools from project files and home-directory folders (existence checks only), always includes the tool it runs in, and asks once to confirm or edit the list before writing. `AGENTS.md` is not evidence for any tool. Supersedes writing every tool's file in the decisions above.
- **create-ignore-files always writes stack folders** — dependency and build folders (e.g. `node_modules/`, `vendor/`, `build/`, framework caches) are written for every selected tool based on manifests or the folder existing, even when `.gitignore` already lists them, because Claude Code and Codex do not apply `.gitignore` to agent reads. Only Cursor's own defaults and patterns already in the same file are skipped. Claude Code uses `Read(**/<dir>/**)` to cover nested folders.
- **create-ignore-files adds stack folders to .gitignore** — missing dependency and build folders are written to a `# gitignore: create-ignore-files` block, whichever tools are selected. A missing `.gitignore` is always created. Folders already listed are left alone; folders with files tracked by git are skipped and reported. Secrets and env lines are not added, and no write git command runs. Supersedes "does not edit `.gitignore`" in the create-ignore-files skill decision above.
- **create-ignore-files adds env files to .gitignore** — `.env` and `.env.*` go into the same `.gitignore` block, with `!.env.example`, `!.env.sample`, and `!.env.template` so example files stay committable. A committed real env file gets a warning to rotate its secrets; nothing is untracked. Other secrets (`*.pem`, `*.key`) stay out of `.gitignore`. Supersedes "Secrets and env lines are not added" in the decision above.

## Deferred

- Distribution: a single zero-dependency `node scripts/install.mjs` for macOS, Linux, and Windows instead of `install.sh` and `install.ps1`, plus a Claude Code plugin marketplace manifest, after commands exist.
- Migrate `commands/` to manual-only skills: `commit-message` and `refine-prompt` become `skills/<name>/SKILL.md` with `disable-model-invocation: true`, installable via `npx skills add`.
- MCP templates: OS-agnostic `.cursor/mcp.json` configs using `${env:NAME}` and `${workspaceFolder}` for Laravel (`laravel-boost`), Next.js (`next-devtools-mcp` + `shadcn`), and Flutter (`dart mcp-server`), as `templates/mcp/` or a `setup-mcp` skill.
- Tighten `rules/engineering/`: merge the universal guardrails (safety, testing, communication) into 1–2 `alwaysApply: true` files, and keep separate `.mdc` files only for glob-scoped rules.
- Workflow skills: `/review` (diff review against AGENTS.md and missing tests), `/verify` (lint, typecheck, tests, then print manual build and migration commands), `/retro` (tighten rules after a messy session).
- Stack add-ons: a README section with install commands for external skills (`laravel/boost`, `vercel-labs/agent-skills`, `flutter/agent-plugins`, `dart-lang/skills`, `pbakaus/impeccable`).
- Additional skills: capture them when they resurface. Do not invent a list.

## Open decisions

- `commit-message`: keep it a command, or convert it to a skill with `disable-model-invocation: true` so the skills CLI can install it.

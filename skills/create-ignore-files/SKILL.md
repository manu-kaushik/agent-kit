---
name: create-ignore-files
description: Create or update agent ignore files for the AI tools the user actually uses (Cursor, Claude Code, Codex, Windsurf, Cline, Gemini, Antigravity). Use for /create-ignore-files, optionally followed by tool names. Keeps env example files visible and adds missing env files and dependency and build folders to .gitignore.
disable-model-invocation: true
---

# Create ignore files

`/create-ignore-files` writes the same secrets and stack folders for each tool the user uses that has a real ignore mechanism. It also adds env files and the project's dependency and build folders to `.gitignore` when they are missing there (see [.gitignore](#gitignore)). It does not run from `/source init`.

## Pick tools

Write files only for the selected tools. Never write a file for a tool that was not selected.

1. **Named tools.** If the command is followed by tool names (`/create-ignore-files cursor claude`), select exactly those. Names: `cursor`, `claude`, `codex`, `windsurf`, `cline`, `gemini`, `antigravity`, `aiexclude`. Skip steps 2 and 3.
2. **Detect.** Select a tool when any of its evidence exists. Always select the tool you are running in. Only list directories and check that paths exist; do not read files in the home directory. `~` is the user's home (`%USERPROFILE%` on Windows).

   | Tool | Project evidence | Home evidence |
   | ---- | ---------------- | ------------- |
   | `cursor` | `.cursor/`, `.cursorignore`, `.cursorrules` | `~/.cursor/` |
   | `claude` | `.claude/`, `CLAUDE.md` | `~/.claude/` |
   | `codex` | `.codex/` | `~/.codex/` |
   | `windsurf` | `.windsurf/`, `.windsurfrules`, `.codeiumignore` | `~/.codeium/windsurf/` |
   | `cline` | `.clinerules`, `.clineignore` | `~/.vscode/extensions/saoudrizwan.claude-dev-*` |
   | `gemini` | `.gemini/`, `GEMINI.md`, `.geminiignore` | `~/.gemini/` |
   | `antigravity` | `.antigravityignore` | `~/.antigravity/`, `~/.gemini/antigravity/` |
   | `aiexclude` | `.aiexclude` | `~/.vscode/extensions/google.geminicodeassist-*` |

   `AGENTS.md` is shared by many tools and is not evidence for any one of them.
3. **Confirm.** Show the selected tools, each with the evidence that selected it, and ask once: write for these, or edit the list. If nothing was detected, ask which tools to write for. Write nothing until the user answers.

Amp has no ignore file. Do not invent one. If the user names Amp, report that it was skipped.

## Shared candidates

Dependency and build folders are always written for every selected tool, based on the project. Detect the stack from manifests at the repo root or one directory down. A pattern the stack does not justify is not a candidate. Also add any pattern from this table whose directory exists at the root or one directory down. List each pattern once.

| Evidence | Patterns |
| -------- | -------- |
| `package.json` | `node_modules/`, `dist/`, `build/`, `out/`, `coverage/`, `.next/`, `.nuxt/`, `.output/`, `.svelte-kit/`, `.turbo/`, `.parcel-cache/` |
| `pyproject.toml`, `requirements.txt`, or `Pipfile` | `.venv/`, `venv/`, `__pycache__/`, `.pytest_cache/`, `.mypy_cache/`, `.ruff_cache/`, `.tox/`, `dist/`, `build/`, `*.egg-info/` |
| `composer.json` | `vendor/` |
| `artisan` (Laravel) | `storage/logs/`, `storage/framework/`, `bootstrap/cache/`, `public/build/` |
| `Gemfile` | `vendor/bundle/`, `.bundle/`, `tmp/`, `log/` |
| `go.mod` with a `vendor/` directory | `vendor/` |
| `Cargo.toml` | `target/` |
| `pom.xml` | `target/` |
| `build.gradle` or `build.gradle.kts` | `build/`, `.gradle/` |
| `pubspec.yaml` | `.dart_tool/`, `build/` |
| `Podfile` at the root or `ios/Podfile` | `Pods/` |
| `*.xcodeproj` or `*.xcworkspace` | `DerivedData/` |
| `*.csproj`, `*.fsproj`, `*.vbproj`, or `*.sln` | `bin/`, `obj/` |

Secrets, for every tool that can express them:

```gitignore
*.pem
*.key
id_rsa
credentials.json
secrets.json
```

Env files, for every tool except Cursor:

```gitignore
.env
.env.*
!**/.env.example
!**/.env.sample
!**/.env.template
```

The `!` lines must come after `.env` and `.env.*`. Do not drop them because `.gitignore` already ignores `.env*`. Drop one only when that exact line already exists outside the managed block.

Cursor already ignores `.env*` by default. In `.cursorignore` only, omit `.env` and `.env.*`, and still write the three `!` lines so example files stay visible.

## Skip rules

Drop a candidate, and record the reason, when:

- The tool's own file already has that pattern outside the managed block. A trailing slash does not make it different.
- The file is `.cursorignore` and the pattern is on Cursor's default list: `node_modules/`, `.next/`, `.nuxt/`, `.venv/`, `venv/`, `__pycache__/`, `.cache/`, `.gradle/`, lockfiles, or `.env*`.

Never drop a pattern because `.gitignore` already has it. Claude Code and Codex do not apply `.gitignore` to agent reads, so `node_modules/`, `vendor/`, and build folders stay readable unless the tool's own file lists them.

Do not scan `node_modules/`, `vendor/`, `dist/`, `build/`, or `.git/`.

## Gitignore-style files

For each selected tool below, use the shared candidates, then the skip rules. Write one pattern per line, no blank lines inside the block. Order: `.env`, `.env.*` (when this file gets them), the three `!` lines, secrets, then stack directories.

| File | Tool | Markers |
| ---- | ---- | ------- |
| `.cursorignore` | Cursor | `# cursor: create-ignore-files` … `# /cursor: create-ignore-files` |
| `.codeiumignore` | Windsurf | `# windsurf: create-ignore-files` … `# /windsurf: create-ignore-files` |
| `.clineignore` | Cline | `# cline: create-ignore-files` … `# /cline: create-ignore-files` |
| `.geminiignore` | Gemini CLI | `# gemini: create-ignore-files` … `# /gemini: create-ignore-files` |
| `.antigravityignore` | Antigravity | `# antigravity: create-ignore-files` … `# /antigravity: create-ignore-files` |

Replace the marked block. Leave every line outside it. Append the block if the markers are missing. Create the file if it is missing.

`.aiexclude` (Gemini Code Assist and Android Studio) cannot un-ignore with `!`. Do not write `.env.*` or any `!` line into it. Write `.env`, `.env.local`, `.env.development`, `.env.production`, `.env.test`, and `.env.staging`, plus the secrets and stack directories. Markers: `# aiexclude: create-ignore-files` and `# /aiexclude: create-ignore-files`. Never create an empty `.aiexclude`. An empty one excludes the whole tree.

Cline's file is deprecated and is not a security boundary. Still write it, and say that in the summary.

## Claude Code

Only when `claude` is selected. File: `.claude/settings.json`. A `.claudeignore` file does nothing. Do not create one.

If the JSON is missing, create `{ "permissions": { "deny": [] } }`. If the file exists and is not valid JSON, or if it contains comments, stop for this file and report that. Do not rewrite it.

Keep every existing key. In `permissions.deny`, remove only rules that exactly match a rule this skill manages, then add the current set. Leave every other deny, ask, and allow rule.

Managed rules, in this order. Deny rules first, then the `!` carve-outs. A `!` rule only carves out an earlier deny in this same file.

```text
Read(.env)
Read(.env.*)
Read(!.env.example)
Read(!.env.sample)
Read(!.env.template)
Read(*.pem)
Read(*.key)
Read(id_rsa)
Read(credentials.json)
Read(secrets.json)
```

Then one `Read(**/<dir>/**)` for each stack directory that survived the skip rules, such as `Read(**/node_modules/**)` or `Read(**/vendor/**)`, so nested folders in a monorepo are covered too.

These rules cover Claude's file tools and shell commands it recognizes, such as `cat`. They do not cover a search that never names the file, or a script that opens the file itself.

## Codex

Only when `codex` is selected. File: `.codex/config.toml`. Permission profiles are beta and do not apply while `sandbox_mode` or `sandbox_workspace_write` is set.

- If either sandbox key is present, write nothing and report that.
- If `default_permissions` is `:danger-full-access`, write nothing and report that.
- If `default_permissions` is another custom profile name, add the deny table to that profile. Do not change `default_permissions`.
- If `default_permissions` is missing, `:workspace`, or `:read-only`, write a profile named `create-ignore-files` that extends that built-in (`:workspace` when the key is missing) and set `default_permissions = "create-ignore-files"`. Report that this selects the profile.

Add only this table, replacing a previous `# codex: create-ignore-files` block when one exists. Do not change network, features, or other filesystem keys.

```toml
# codex: create-ignore-files
"**/.env" = "deny"
"**/.env.*" = "deny"
"**/.env.example" = "read"
"**/.env.sample" = "read"
"**/.env.template" = "read"
"**/*.pem" = "deny"
"**/*.key" = "deny"
"**/id_rsa" = "deny"
"**/credentials.json" = "deny"
"**/secrets.json" = "deny"
# /codex: create-ignore-files
```

Put stack directories in that same block as `"**/<dir>/**" = "deny"` when they survived the skip rules. The example paths are `read` so they stay available. A broader deny does not cover a more specific path.

When creating the profile, use this shape and nothing else:

```toml
default_permissions = "create-ignore-files"

[permissions.create-ignore-files]
extends = ":workspace"

[permissions.create-ignore-files.filesystem.":workspace_roots"]
```

## .gitignore

Always runs, whichever tools are selected. Env files and stack folders from the shared candidates go here. Other secrets (`*.pem`, `*.key`, and so on) are not added.

Env lines, in this order:

```gitignore
.env
.env.*
!.env.example
!.env.sample
!.env.template
```

1. A line is already covered when `.gitignore` anywhere (outside or inside the managed block) has the same pattern, ignoring a leading `/`, a trailing `/`, or a leading `**/`. `.env*` covers both `.env` and `.env.*`. Leave covered lines alone. Still add each `!` example line unless that exact line exists, so example files stay committable.
2. If a stack folder exists and git tracks files inside it (`git ls-files -- <dir>` prints anything), do not add it. Report it under **Skipped** as tracked, since ignoring it would hide committed files such as a checked-in Go `vendor/`.
3. If git already tracks a real env file (`git ls-files -- .env '.env.*'` lists anything other than the example files), still add the env lines, and warn that the file is committed: ignoring it does not remove it from git or its history, and any secrets in it should be rotated.
4. Write the remaining lines between `# gitignore: create-ignore-files` and `# /gitignore: create-ignore-files`, one per line: env lines first, then stack folders in table order. Replace that block if it exists. Leave every line outside it.
5. If `.gitignore` is missing at the repo root, always create it, with the block when there are lines to add, or empty otherwise. If it exists and no line is left to add, change nothing and do not write an empty block.

Never run `git rm`, `git rm --cached`, or any write git command. Folders that were committed before stay tracked; say so if you see that.

## Summary

Start with the selected tools and how each was selected (named, detected with its evidence, or confirmed by the user). For each file, report **Added**, **Skipped** (with the reason), and **Left in place**. Name any Codex case that wrote nothing, and Amp when the user named it, under **Skipped**. Do not list tools that were not selected.

Report `.gitignore` the same way: lines **Added**, **Already ignored**, and **Skipped** (tracked by git), plus the warning for any committed env file.

Do not claim a terminal, MCP server, or unrecognized shell command is blocked.

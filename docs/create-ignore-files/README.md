# create-ignore-files skill

Write managed ignore rules for the AI tools you actually use. Example env files stay visible. Missing env files and dependency and build folders are also added to `.gitignore`.

## Install

```bash
npx skills add manu-kaushik/agent-kit --skill create-ignore-files
```

Manual install: copy [`skills/create-ignore-files/`](../../skills/create-ignore-files/) to your agent's skills directory.

Open a project and run `/create-ignore-files`. `/source init` does not run this skill.

## Which tools

Only the tools you use get a file.

- **Name them:** `/create-ignore-files cursor claude` writes for exactly those. Names: `cursor`, `claude`, `codex`, `windsurf`, `cline`, `gemini`, `antigravity`, `aiexclude`.
- **Or let it detect:** with no names, it checks the project (e.g. `.cursor/`, `.claude/`, `CLAUDE.md`, `GEMINI.md`, existing ignore files) and your home folder (e.g. `~/.cursor/`, `~/.claude/`, `~/.codex/`, `~/.gemini/`). The tool you run it from is always included. It shows the list with the reason for each tool and asks once before writing.

## Files

| Tool | File | Notes |
| ---- | ---- | ----- |
| Cursor | `.cursorignore` | Does not repeat Cursor's default `.env*` or `node_modules/` list. Writes `!` lines so example env files stay visible. |
| Claude Code | `.claude/settings.json` | `Read` deny rules. `.claudeignore` has no effect and is not created. |
| Codex | `.codex/config.toml` | Deny rules on a permission profile. Skipped when `sandbox_mode` is set, or when the profile is `:danger-full-access`. |
| Windsurf | `.codeiumignore` | Gitignore syntax. |
| Cline | `.clineignore` | Gitignore syntax. Deprecated, and not a security boundary. |
| Gemini CLI | `.geminiignore` | Gitignore syntax. |
| Antigravity | `.antigravityignore` | Gitignore syntax. |
| Gemini Code Assist, Android Studio | `.aiexclude` | No `!` support. Lists concrete env names instead of `.env.*`, so `.env.example` is not excluded. |
| Amp | — | No ignore file. Amp's docs reject one. |

Each file is written only when its tool is selected. Each file keeps a marked block. A later `/create-ignore-files` replaces that block and leaves your other lines in place.

## What gets ignored

Secrets: `*.pem`, `*.key`, `id_rsa`, `credentials.json`, `secrets.json`.

Env files, except on Cursor (which already ignores `.env*`): `.env` and `.env.*`, with `.env.example`, `.env.sample`, and `.env.template` kept visible.

Dependency and build folders, based on the project's manifests (or the folder existing):

| Project | Folders |
| ------- | ------- |
| Node (`package.json`) | `node_modules/`, `dist/`, `build/`, `out/`, `coverage/`, `.next/`, `.nuxt/`, `.output/`, `.svelte-kit/`, `.turbo/`, `.parcel-cache/` |
| Python | `.venv/`, `venv/`, `__pycache__/`, `.pytest_cache/`, `.mypy_cache/`, `.ruff_cache/`, `.tox/`, `dist/`, `build/`, `*.egg-info/` |
| PHP (`composer.json`) | `vendor/` |
| Laravel (`artisan`) | `storage/logs/`, `storage/framework/`, `bootstrap/cache/`, `public/build/` |
| Ruby (`Gemfile`) | `vendor/bundle/`, `.bundle/`, `tmp/`, `log/` |
| Go with `vendor/` | `vendor/` |
| Rust | `target/` |
| Maven / Gradle | `target/` / `build/`, `.gradle/` |
| Flutter / Dart | `.dart_tool/`, `build/` |
| iOS | `Pods/`, `DerivedData/` |
| .NET | `bin/`, `obj/` |

These are written even when `.gitignore` already lists them, because Claude Code and Codex do not apply `.gitignore` to agent reads. Claude Code rules use `**/<dir>/**`, so nested folders in a monorepo are covered.

## .gitignore

Env files (`.env`, `.env.*`) and the same dependency and build folders are added to `.gitignore` when it doesn't already list them, inside a `# gitignore: create-ignore-files` block. `.env.example`, `.env.sample`, and `.env.template` stay committable. This runs whichever tools you pick. Your other lines are left alone. If the project has no `.gitignore`, one is always created.

- Other secrets (`*.pem`, `*.key`, and so on) are not added to `.gitignore`.
- If a real `.env` file is already committed, you get a warning: ignoring it does not remove it from git history, so rotate any secrets in it.
- A folder whose files are already committed (for example a checked-in Go `vendor/`) is skipped and reported, not ignored.
- Nothing is removed from git. Folders that were committed before stay tracked until you untrack them yourself.

Cursor skips anything on its own default list (`node_modules/`, `.next/`, `.venv/`, and others). A pattern already outside the managed block in the same file is skipped. The example-file exceptions are still written.

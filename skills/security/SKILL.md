---
name: security
description: Scan project dependencies for known vulnerabilities and apply non-breaking fixes. Use only for /security init, /security search, /security fix, or /security snooze, or when the user accepts the security scan reminder from AGENTS.md or CLAUDE.md. Do not run it on your own initiative.
---

# Security

`/security` audits dependencies with each ecosystem's own auditor, fixes what it safely can, and reminds the user when a scan is due. The reminder lives in the guidance file every agent already loads, so it works in any agent without hooks.

State lives in `.agents/security.json`. Never use `SECURITY.md`; GitHub treats that file as the vulnerability-disclosure policy.

Never install an auditor or package manager. Never build, commit, or edit `.gitignore`.

## State file

`.agents/security.json`:

```json
{
  "interval_days": 7,
  "last_search": null,
  "snooze_until": null,
  "open_findings": { "critical": 0, "high": 0, "moderate": 0, "low": 0 }
}
```

Dates are `YYYY-MM-DD`. Use today's date from context, or `date +%F` when it is not available. Keep any keys you do not recognize. If the file exists and is not valid JSON, stop and report that. Do not rewrite it.

## Commands

| Command | Writes | Purpose |
| ------- | ------ | ------- |
| `/security init [days]` | State file, reminder block | Set the interval (default 7) and install the reminder |
| `/security search` | State file only | Run auditors and report findings |
| `/security fix` | Lockfiles, manifests, state file | Apply non-breaking fixes after one approval |
| `/security snooze <days>` | State file only | Silence the reminder until today + days |

## init

Flags: `--agents` or `--claude`, like the source skill.

1. If the state file is missing, create it with the shape above and `interval_days` set to the argument, or 7. If it exists, change only `interval_days`, and only when an argument was given.
2. Pick guidance files. With a flag, use only that file (`AGENTS.md` or `CLAUDE.md`), creating it if missing. Without a flag, use every one that exists. If neither exists, create `AGENTS.md` containing only the reminder block.
3. In each chosen file, replace the text between the markers if they exist. Otherwise append the block at the end. Leave every line outside the markers alone.
4. Report the interval, the files written, and that no scan has run yet. Offer `/security search`.

## Reminder block

Write exactly this:

```markdown
<!-- security: reminder -->

## Security scan reminder

At the start of a chat, read `.agents/security.json`. Use today's date from context, or `date +%F` if it is not available. If today is on or after `last_search` + `interval_days` (or `last_search` is null), and after `snooze_until`, tell the user once that a security scan is due, with the last run date, and ask whether to run `/security search`. Run it only if the user agrees. If they decline, change nothing.

If `.agents/security.json` is missing, ask the user once whether to recreate it with `/security init` (default 7 days) and keep this reminder, or remove this block from the guidance file. Remove only the lines from `<!-- security: reminder -->` through `<!-- /security: reminder -->`. If the user picks neither, change nothing.

<!-- /security: reminder -->
```

Ask at most once per chat. Do not repeat the reminder on later messages.

## search

Read-only except for the state file. Look for lockfiles at the repo root and one directory down. Do not scan `node_modules/`, `vendor/`, `dist/`, `build/`, or `.git/`. Run each auditor in the directory that holds its lockfile.

| Lockfile | Auditor |
| -------- | ------- |
| `package-lock.json` | `npm audit --json` |
| `pnpm-lock.yaml` | `pnpm audit --json` |
| `yarn.lock` | `yarn npm audit --json` on Yarn 2+, `yarn audit --json` on Yarn 1 |
| `bun.lock` | `bun audit` |
| `composer.lock` | `composer audit --locked --format=json` |
| `uv.lock`, `poetry.lock`, or `requirements*.txt` | `pip-audit` (with `-r <file>` for requirements files) |
| `Cargo.lock` | `cargo audit --json` |
| `go.sum` | `govulncheck ./...` |
| `Gemfile.lock` | `bundle audit check` |
| `packages.lock.json`, `*.csproj`, `*.fsproj`, or `*.sln` | `dotnet list package --vulnerable --include-transitive` |

If `osv-scanner` is installed, also run `osv-scanner scan -r .`. It covers lockfiles with no auditor above, such as `pubspec.lock`, `pom.xml`, and `gradle.lockfile`.

If a lockfile has no auditor above, or its auditor is missing, and `osv-scanner` is not installed, list it under **Not covered** and suggest installing OSV-Scanner (`go install github.com/google/osv-scanner/v2/cmd/osv-scanner@latest`, or a release binary from https://github.com/google/osv-scanner/releases). Do not install it.

If an auditor is not on the PATH, skip it and name it under **Skipped**. If an auditor fails for another reason (network, missing install), report its error and continue with the rest. A non-zero exit that comes with findings is not a failure.

Merge findings across auditors. Two findings are the same when they share an advisory ID or alias (GHSA, CVE, OSV) for the same package. Keep the higher severity. Map severities to `critical`, `high`, `moderate`, `low`; treat `medium` as `moderate`.

Then write `last_search` (today) and `open_findings`, and set `snooze_until` to null.

## fix

1. Use the findings from `search` in this chat. If there are none, run `search` first. If nothing is open, report that and stop.
2. Build the command list. Non-breaking fixes only:

   | Ecosystem | Command |
   | --------- | ------- |
   | npm | `npm audit fix` (never `--force`) |
   | pnpm | `pnpm update <pkg>` |
   | Yarn | `yarn up <pkg>` (Yarn 2+), `yarn upgrade <pkg>` (Yarn 1) |
   | Bun | `bun update <pkg>` |
   | Composer | `composer update <vendor/pkg> --with-dependencies` |
   | Python | Raise the pin in the manifest to the fixed version, then the project's own lock or install command |
   | Cargo | `cargo update -p <crate>` |
   | Go | `go get <module>@<fixed>`, then `go mod tidy` |
   | Bundler | `bundle update --conservative <gem>` |
   | .NET | `dotnet add <project> package <pkg> --version <fixed>` (direct packages only; report transitive ones) |

   A fix that needs a new major version of a direct dependency goes in a separate **Major upgrades** list. Never put it in the main list.
3. Print both lists with every exact command. Ask once for approval of the main list, and separately for each major upgrade. Run nothing before the user agrees.
4. Run the approved commands. Stop at the first failure and report it. Do not retry or try another command without approval.
5. Run the project's tests: the Test command in `SOURCE.md` when present, otherwise the obvious test script (`npm test`, `composer test`, `pytest`, `cargo test`, `go test ./...`, `dotnet test`). Do not run a build.
6. Run `search` again to update the state file.

## snooze

Set `snooze_until` to today + days. Change nothing else. If the state file is missing, say so and offer `/security init`.

## Summary

For `search`, report findings grouped by severity, highest first. For each one: ecosystem, package, installed version, fixed version (or "no fix"), direct or transitive, and advisory ID. Then list **Skipped** auditors with the reason, and **Not covered** lockfiles with the OSV-Scanner suggestion.

For `fix`, report **Fixed**, **Still open** (with the reason: no fix available, major upgrade declined, or command failed), and the test result.

Do not claim the project is secure. These tools only see known advisories in dependencies, not the project's own code.

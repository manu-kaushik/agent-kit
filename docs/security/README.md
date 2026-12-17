# security skill

Scan project dependencies for known vulnerabilities, apply non-breaking fixes, and get reminded when a scan is due. Works in any agent that reads `AGENTS.md` or `CLAUDE.md` — no hooks, no GitHub.

## Install

```bash
npx skills add manu-kaushik/agent-kit --skill security
```

Manual install: copy [`skills/security/`](../../skills/security/) to your agent's skills directory.

## Usage

| Command | What it does |
| ------- | ------------ |
| `/security init [days]` | Creates `.agents/security.json` with the interval (default 7 days) and writes the reminder block into `AGENTS.md` and/or `CLAUDE.md`. Flags `--agents` or `--claude` pick one file. |
| `/security search` | Runs the auditor for each lockfile it finds and reports findings by severity. Updates the last-run date. |
| `/security fix` | Lists the exact upgrade commands, asks once, then runs them, runs the tests, and scans again. Major upgrades are listed separately and need their own approval. |
| `/security snooze <days>` | Silences the reminder for that many days. |

## The reminder

`init` writes a marked block into your guidance file:

```markdown
<!-- security: reminder -->
...
<!-- /security: reminder -->
```

Every agent loads that file at the start of a chat. When the interval has passed since the last scan, the agent tells you once and asks whether to run `/security search`. Saying no changes nothing, so you are asked again in the next chat. Use `/security snooze <days>` to quiet it.

If `.agents/security.json` has been deleted, the agent asks once whether to recreate it or remove the reminder block.

Re-running `init` replaces only the marked block.

## State file

```json
{
  "interval_days": 7,
  "last_search": "2026-12-17",
  "snooze_until": null,
  "open_findings": { "critical": 0, "high": 1, "moderate": 2, "low": 0 }
}
```

Commit it to share the schedule with your team, or add it to `.gitignore` to keep it personal. The skill does not edit `.gitignore`. It never uses `SECURITY.md`, which GitHub reserves for a vulnerability-disclosure policy.

## Auditors

| Lockfile | Auditor |
| -------- | ------- |
| `package-lock.json` | `npm audit` |
| `pnpm-lock.yaml` | `pnpm audit` |
| `yarn.lock` | `yarn npm audit` or `yarn audit` |
| `bun.lock` | `bun audit` |
| `composer.lock` | `composer audit` |
| `uv.lock`, `poetry.lock`, `requirements*.txt` | `pip-audit` |
| `Cargo.lock` | `cargo audit` |
| `go.sum` | `govulncheck` |
| `Gemfile.lock` | `bundle audit` |
| `packages.lock.json`, `*.csproj`, `*.fsproj`, `*.sln` | `dotnet list package --vulnerable` |

[OSV-Scanner](https://github.com/google/osv-scanner) runs too when installed, and covers lockfiles with no auditor above, such as `pubspec.lock`, `pom.xml`, and `gradle.lockfile`. When a lockfile is not covered and OSV-Scanner is missing, the report lists it under **Not covered** with the install command. Missing auditors are skipped and reported; the skill never installs them.

## Limits

- The reminder only appears when you start an agent chat in the project, and it relies on the agent following the guidance file.
- Auditors need network access.
- `fix` runs package managers, which change lockfiles and may run install scripts. It shows every command first and never uses `npm audit fix --force`.
- Only known advisories in dependencies are checked, not your own code.

# agent-kit

Personal, reusable kit of AI-agent skills, commands, and optional rules — portable across Cursor, Claude Code, Codex, and other agents supported by the skills CLI.

## Skills

### source

Persistent project memory for any repo; creates and maintains `SOURCE.md` plus agent guidance files. [Full reference →](docs/source/)

```bash
npx skills add manu-kaushik/agent-kit --skill source
```

Run `/source init` in a project to bootstrap. Manual install: copy [`skills/source/`](skills/source/) to your agent's skills directory.

### create-ignore-files

Creates agent ignore files only for the tools you use (Cursor, Claude Code, Codex, Windsurf, Cline, Gemini, Antigravity), detected or named. Keeps `.env.example` visible and adds missing env files and dependency and build folders to `.gitignore`. [Full reference →](docs/create-ignore-files/)

```bash
npx skills add manu-kaushik/agent-kit --skill create-ignore-files
```

Run `/create-ignore-files` in a project. Manual install: copy [`skills/create-ignore-files/`](skills/create-ignore-files/) to your agent's skills directory.

### security

Audits dependencies with each ecosystem's own tool (npm, Composer, pip, Cargo, Go, Bundler, .NET, OSV-Scanner), applies non-breaking fixes after approval, and reminds you in any agent when a scan is due. [Full reference →](docs/security/)

```bash
npx skills add manu-kaushik/agent-kit --skill security
```

Run `/security init` in a project, then `/security search` and `/security fix`. Manual install: copy [`skills/security/`](skills/security/) to your agent's skills directory.

## Commands

### commit-message

Conventional commit message for staged changes; prints the message only, never commits. [Full reference →](docs/commit-message/)

Copy [`commands/commit-message.md`](commands/commit-message.md) to your agent's commands directory (e.g. `~/.cursor/commands/`).

### refine-prompt

Turns a short request into a scoped implementation brief grounded in the repo; prints the brief only, never starts the work. [Full reference →](docs/refine-prompt/)

Copy [`commands/refine-prompt.md`](commands/refine-prompt.md) to your agent's commands directory (e.g. `~/.cursor/commands/`).

## Rules

### Engineering standards

Optional principles, code quality, testing, safety, and communication rules. Copy the topics a project needs. [Full reference →](docs/engineering-standards/)

Cursor: copy files from [`rules/engineering/`](rules/engineering/) into the project's `.cursor/rules/`. Other agents: paste the bullets into `AGENTS.md` after the project-specific marker. `npx skills add` does not install these.

## License

[MIT](LICENSE)

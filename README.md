# Foreman

A small AI team for [Claude Code](https://code.claude.com/docs/en/sub-agents). You give one task; a team leader rewrites it as a ticket, checks it can work, picks only the stages it needs, builds, tests and reviews.

## The team
| Role | When |
|---|---|
| Team leader (`/foreman`) | every ticket |
| `backend-developer` | server code |
| `frontend-developer` | screen code |
| `infra-developer` | deployment files |
| `ui-designer` | new or changed screens |
| `backend-designer` | new data, endpoints or business rules |
| `infra-designer` | hosting, secrets, outside services |
| `qa` | server logic or user flows |
| `ux-reviewer` | screens or languages |
| `/code-review`, `/security-review` (built into Claude Code) | code; sensitive areas |

## Install
From your project folder, with this repository cloned next to it. Existing files with the same names are kept.

```bash
mkdir -p .claude && cp -Rn ../foreman/.claude/agents ../foreman/.claude/skills .claude/ && cp -Rn ../foreman/.cursor ../foreman/.github .
```

```bash
cp -n ../foreman/.claude/foreman.example.md .claude/foreman.md
```

Then run `/foreman-setup` in Claude Code, once per project. It asks which repositories belong to the project (backend, frontend and so on), fills in `.claude/foreman.md`, draws how they connect in `docs/repo-graph.md` and records versions in `docs/versions.md` and lists the MCP servers the project needs, without installing any until you agree. It also sets a model for each helper: `haiku`, `sonnet`, `opus` or `auto`, where the team leader picks per ticket.

## Use with GitHub issues

### 1. Once
Install the [GitHub CLI](https://cli.github.com/) and sign in with `gh auth login`, using the account that owns the repository.

### 2. Add a ticket
On GitHub: **Issues → New issue → Task**, fill in what you want, "done when" and what is not included. Or from the chat:

```
/foreman-new customers should be able to check the status of their order
```

It shows the draft and creates the issue only after you say yes.

### 3. Start it
In Claude Code or in Cursor's agent chat, give the number or the URL:

```
/foreman-ticket 12
```

```
/foreman-ticket https://github.com/OWNER/REPO/issues/12
```

In Claude Code, writing "implement issue 12" should also start it. The team leader reads the issue, rewrites it, checks it can work and **stops for your approval** before building. Progress is kept in `tickets/12-*.md`, so the same command resumes it.

| Command | What it does |
|---|---|
| `/foreman-setup` | once per project: repositories, graph, MCP servers, models |
| `/foreman-new <sentence>` | drafts a GitHub issue |
| `/foreman-ticket <number or URL>` | works on an issue |
| `/foreman <task>` | a task without an issue |

### Claude Code and Cursor
Claude Code uses `.claude/skills`. Cursor has wrappers in `.cursor/commands` that point to the same files, so there is one copy of the rules; a command may show twice if Cursor also lists the skill. In Cursor, model names and helper agents may not work the same way; if it cannot start a helper, it does that role itself. **Not tried in Cursor yet.**

### Where tickets live
Keep them in this repository to manage several projects from one place (list them in `.claude/foreman.md`), or in each project's own repository.

### Your own private copy
Keep project names, tickets and profiles out of a public repository. Make a private copy (a fork of a public repository cannot be private):

```bash
git clone https://github.com/slem050/foreman.git foreman-private
```

```bash
cd foreman-private && git remote rename origin upstream && git remote set-url --push upstream DISABLED
```

```bash
gh repo create foreman-private --private --source . --remote origin --push
```

Later updates: `git pull upstream main`.

## How it works
Intake, rewrite, feasibility check, choose stages, approval, design, build, verify, review, report, pull request. Every handoff is logged in the ticket under `tickets/`. The full rules are in [the skill file](.claude/skills/foreman/SKILL.md); the ideas behind them are in [ticket handling](docs/ticket-handling.md).

## Status
New and lightly tested: one dry run of the planning stages. `/foreman-setup` has not been run. The full flow has not been run from start to finish.

The `qa` and `ux-reviewer` agents list the browser tools of the Claude desktop app. Elsewhere, replace those tool names with your own browser tools.

## Licence
MIT, see [LICENSE](LICENSE).

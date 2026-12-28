# Foreman

A small AI team for [Claude Code](https://code.claude.com/docs/en/sub-agents). You give one task; a team leader rewrites it as a ticket, checks it can work, picks only the stages it needs, builds, tests and reviews.

## The team
| Role | When |
|---|---|
| Team leader (`/foreman`), also builds | every ticket |
| `ui-designer` | new or changed screens |
| `backend-designer` | new data, endpoints or business rules |
| `infra-designer` | hosting, secrets, outside services |
| `qa` | server logic or user flows |
| `ux-reviewer` | screens or languages |
| `/code-review`, `/security-review` (built into Claude Code) | code; sensitive areas |

## Install
From your project folder, with this repository cloned next to it. Existing files with the same names are kept.

```bash
mkdir -p .claude && cp -Rn ../foreman/.claude/agents ../foreman/.claude/skills .claude/
```

```bash
cp -n ../foreman/.claude/foreman.example.md .claude/foreman.md
```

Edit `.claude/foreman.md` to describe your project.

## Use
Open Claude Code in your project and type:

```
/foreman customers should be able to check the status of their order
```

It stops for your approval once, before design and build. It also asks before deleting data, spending money, creating accounts, sending anything outside your computer, committing or publishing.

## How it works
Intake, rewrite, feasibility check, choose stages, approval, design, build, verify, review, report, pull request. Every handoff is logged in the ticket under `tickets/`. The full rules are in [the skill file](.claude/skills/foreman/SKILL.md); the ideas behind them are in [ticket handling](docs/ticket-handling.md).

## Status
New and lightly tested: one dry run of the planning stages. The full flow has not been run from start to finish.

The `qa` and `ux-reviewer` agents list the browser tools of the Claude desktop app. Elsewhere, replace those tool names with your own browser tools.

## Licence
MIT, see [LICENSE](LICENSE).

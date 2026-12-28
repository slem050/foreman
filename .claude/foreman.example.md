# Project profile (copy to .claude/foreman.md and edit)

## Repositories
| Name | Role | Path | Remote | State |
|---|---|---|---|---|
| web | frontend | `.` | none | active |
| api | backend | `../api` | none | planned |

## MCP servers
| MCP server | Needed for | Which role uses it | Status |
|---|---|---|---|
| browser | trying screens | qa, ux-reviewer | missing |

## Models
`auto` lets the team leader pick per ticket. Or set `haiku`, `sonnet` or `opus`.

| Role | Model |
|---|---|
| ui-designer | auto |
| backend-developer | auto |
| frontend-developer | auto |
| infra-developer | auto |
| backend-designer | auto |
| infra-designer | auto |
| qa | auto |
| ux-reviewer | auto |

Highest model allowed: opus

## Project
- **Source of truth:** `README.md`
- **Test:** `npm test`
- **Run:** `npm start`, at http://localhost:3000
- **Languages:** English
- **Sensitive:** personal data, sign-in, payments, secrets
- **House rules:** no new dependencies without asking

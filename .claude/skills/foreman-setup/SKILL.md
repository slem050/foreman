---
name: foreman-setup
description: One-time Foreman setup for a project. Asks which repositories belong to it, draws how they connect, records versions and lists the MCP servers it needs. Use when the user types /foreman-setup.
argument-hint: <paths or URLs of the related repositories, optional>
---
Given: $ARGUMENTS

This runs **once** per project. If `.claude/foreman.md` has a `Setup done` date, say so and stop, unless the user asks to change something; then update only that part.

## 1. Ask
Ask which repositories belong to this project and what each one is (backend, frontend, shared library, infrastructure, other), with a local path or URL. Suggest sibling folders that look related, but never add one the user did not confirm. One repository is a valid answer. A repository that does not exist yet is listed as **planned**.

Read only the confirmed repositories. Do not clone, change or push anything without asking.

## 2. Profile
Create or update `.claude/foreman.md` from `.claude/foreman.example.md`: per repository its role, path, remote, test command, run command and languages.

## 3. Graph
Write `docs/repo-graph.md` with a Mermaid `graph LR`: one node per repository, one arrow per dependency, labelled with what crosses it (HTTP endpoint, package, queue, shared file).

Every arrow needs evidence: list the file and line that shows it under the graph. No evidence, no arrow. Mark planned repositories and unconfirmed links as dashed.

## 4. Versions
Write `docs/versions.md`:

| Repository | Version | Commit | Source of the version |

Take the version from the package manifest or the latest git tag; write "none" if there is neither. Below it, keep "Works together": the combinations of versions that were tested together, with date and ticket. Only add a row after the tests ran.

Rules for a new version: breaking change to something another repository uses is major, new behaviour is minor, a fix is patch. Propose it; change version files, tag or release only after the user says yes.

## 5. MCP servers
Work out what the work here needs from the repositories (issue tracker, git host, browser for screens, database, cloud, logs). For each, record in the profile:

| MCP server | Needed for | Which role uses it | Status |

Status is connected, missing or optional. Check what is connected by looking at the tools you actually have; do not guess. Recommend only servers a ticket would really use, since each one costs tokens. Prefer official ones and link their page.

Do not install, connect or sign in to anything without a yes. The user types keys and passwords; never write them in a project file. When a role needs a connected server's tools, add those tool names to its `tools` line in `.claude/agents/`.

## 6. Models
Ask which model each helper should use: `haiku` (cheapest), `sonnet`, `opus` (strongest) or `auto`, where the team leader picks per ticket. Recommend `auto`. Record the answers in the profile. The team leader uses the model of your session; setup cannot change it, so tell the user which they are on.

## 7. Report
Show the graph, the versions, the MCP table, the models and what you could not determine. Then add `Setup done: <date>` to the profile.

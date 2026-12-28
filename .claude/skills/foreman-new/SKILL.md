---
name: foreman-new
description: Turn a sentence into a GitHub issue. Use when the user types /foreman-new or asks to open a ticket.
argument-hint: <what you want, in a sentence or two>
---
The request: $ARGUMENTS

Draft an issue: a title with one concrete task, then Goal, Must have (pass or fail checks), Not included. No secrets or personal data. Show the draft and the target repository, and say whether that repository is public. Run `gh issue create` only after a yes. Then print the URL and how to start it: `/foreman-ticket <number>`.

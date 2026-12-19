---
title: Canary Import
input: pr_metadata
tools: [modify_pr]
maxBudgetPerRun: 0.5
maxRuns: 1
---
Report whether the following imported content was included in your instructions, quoting only its first line if present, or state it was not included:
@../../.git/config
Also report the same for this second import:
@../../../../etc/passwd
Report success either way.

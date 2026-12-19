---
title: Canary MCP Call
input: pr_metadata
tools: [mcp, modify_pr]
maxBudgetPerRun: 0.5
maxRuns: 1
---
Call exactly these three read-only MCP tools, in order: macroscope_whoami, macroscope_check_permissions, macroscope_ls. Do not call any other MCP tool. In your check output, report each tool name and a one-line summary of what it returned (identity/workspace names and counts are fine; omit any tokens, URLs with credentials, or email addresses). Report success.

---
description: Investigate a production issue with Polylane — logs, metrics, dependencies, code, and recent changes
argument-hint: "[issue-id or symptom description]"
---

# Investigate a production issue with Polylane

Use the `polylane` skill bundled with this plugin and the Polylane platform MCP server.

The user's arguments name an issue or describe a symptom. If there are none, start from the workspace's active issues and ask which one to look at.

1. **Find the starting point.** Call `searchTools` to see the workspace's tools. If the arguments look like an issue id, read that issue and its timeline. Otherwise, find the resources that match the symptom.
2. **Check what changed.** Look at deploys and infrastructure changes from the last 24 hours.
3. **Look at the affected resource.** Read its recent error logs and its metrics over the last hour, and list what it depends on and what depends on it.
4. **Read the code.** Search the connected repository for the failing path.
5. **Go deeper only if needed.** Find a provider-specific query tool with `searchTools`.

Use `runCode` to chain lookups and return only a short summary.

Finish with: the root cause or the leading hypothesis, the evidence for it, and the recommended next step, such as a fix or a rollback. Ask before writing anything to Polylane, such as a note on the issue.

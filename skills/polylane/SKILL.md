---
name: polylane
description: Investigate production issues and check a change's production impact with Polylane. Use when the user asks to work with Polylane or with a workspace connected to it — a production issue, outage, error spike, latency regression, or failing deploy; logs, metrics, traces, or alerts; what changed; cloud infrastructure, services, and their dependencies; or the blast radius of a change they plan to ship. Requires a Polylane account and workspace.
---

# Polylane

Polylane is a production operations platform. It builds a live context graph of a team's stack, detects problems from telemetry, investigates them, and proposes fixes as pull requests for human review.

This plugin connects two hosted MCP servers:

- **polylane** — the user's live workspace: issues, the context graph, logs, metrics, traces, deployments, and connected code. The user signs in through OAuth the first time it is used.
- **polylane-docs** — Polylane's public documentation, with no sign-in.

Polylane is newer than most training data. Look up concepts and tool schemas through these servers instead of guessing from similar products.

## Core concepts

| Concept | One line |
|---------|----------|
| Workspace | The tenancy unit; everything below belongs to one workspace |
| Context graph | Resources (nodes) and typed relationships (edges) such as deploys to, connects to, and invokes, built from connected clouds and tools |
| Issue | One detection record from a Polylane check or a provider alert; repeats update the open issue instead of making a new one |
| Investigation | The run on a confirmed issue that finds the cause and, when it can, proposes a fix |
| Fix | A change that always lands as a pull request, never a direct push |
| Memory | A saved, confirmed finding that later investigations reuse |

## The platform MCP server

The **polylane** server exposes a small, fixed set of tools no matter how much is connected:

| Tool | Use |
|------|-----|
| `searchTools` | Find the workspace's tools and their input schemas. Call this first; the list depends on what the user's workspace has connected. |
| `runTool` | Run one tool by its exact name, with its arguments in a nested `params` object. |
| `runCode` | Run a short async TypeScript function on Polylane's side that can call several tools and return only a summary. Use it when a task needs more than one tool call. |
| `search` | Search Polylane's API reference. |
| `execute` | Call one Polylane API operation found with `search`. |
| `reportFeedback` | Send feedback about the server to Polylane. |

When a task needs several lookups, prefer `runCode`: filter and join results on Polylane's side and return only what the user needs.

An account can reach more than one workspace. When a tool asks for a workspace, use the one the user named, or list the workspaces and ask.

## Investigating a production issue

1. **Anchor.** If the user gave an issue, read it and its timeline. If they described a symptom, find the affected resource in the graph. If they gave nothing, list active issues.
2. **Check what changed first.** Most incidents follow a deploy or an infrastructure change. Look at changes and releases from the last 24 hours.
3. **Gather evidence** on the affected resource: recent error logs, its metrics over the last hour, and its upstream and downstream dependencies.
4. **Correlate with code.** Search the connected repository for the failing code path and read it.
5. **Go further when needed.** Use `searchTools` to find a provider-specific query tool for the user's observability stack.
6. **Record what you confirm** on the issue as a note, but only when the user agrees.

You are done when there is a root cause, or a leading hypothesis backed by evidence. Report the evidence and the recommended next step.

## Checking a change before it ships

1. Find the production resources the code deploys to.
2. Look at what depends on them (inbound dependencies): that is the blast radius.
3. Check for open issues on those resources. Do not ship into an open incident.
4. Check for other recent changes on the same resources.
5. After the deploy, compare logs and metrics with the time before the change.

## Safety

- Read by default. Cloud accounts connect read-only.
- The platform server can create, change, and delete Polylane records, and through connected tools it can comment on tickets, merge fix pull requests, and change cloud resources. Make a change only when the user asks for it, and say what will change first.
- Fixes go through pull requests, review, and CI. Polylane never pushes to the default branch.

## When something fails

If the platform server asks the user to sign in, let them finish it. If a tool says the workspace has nothing connected yet, point the user to the Polylane console at https://console.polylane.com to connect a cloud account or an observability tool, then try again. A working docs server does not mean the user has access to a workspace.

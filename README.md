# Polylane plugin for Claude

Investigate production issues and check a change's impact before you ship it, using [Polylane](https://polylane.com) from Claude.

This branch is the version the Claude plugin directory reads. Other agents read the main branch.

## What's included

- **Skill: polylane** — how to investigate incidents and check blast radius with Polylane.
- **Command: investigate** — walk through a production issue: recent changes, logs, metrics, dependencies, and code.
- **Command: onboard** — sign in, pick a workspace, and see what is connected.
- **MCP server: polylane** — your live Polylane workspace, at https://mcp.polylane.com/mcp. You sign in through OAuth the first time Claude uses it.
- **MCP server: polylane-docs** — Polylane's public documentation, at https://docs.polylane.com/mcp. No sign-in.

## Requirements

A Polylane account and workspace. Sign up at https://polylane.com.

## Data and privacy

Both MCP servers are hosted by Polylane and receive the requests Claude makes to them. The platform server reads and, when you ask, changes data in your Polylane workspace and connected tools. See the [privacy policy](https://polylane.com/privacy/) and [terms](https://polylane.com/terms/).

## Support

- [Documentation](https://docs.polylane.com/tools/plugins)
- [Support](https://polylane.com/developers/#support)
- [Security policy](SECURITY.md)

## License

MIT

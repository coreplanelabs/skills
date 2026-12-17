# Polylane plugin for Claude

Investigate production issues and check a change's impact before it ships, using [Polylane](https://polylane.com) from Claude.

## What's included

- **Skill: polylane** — how to investigate incidents and check blast radius with Polylane.
- **Command: investigate** — walk through a production issue: recent changes, logs, metrics, dependencies, and code.
- **Command: onboard** — sign in, pick a workspace, and see what is connected.
- **MCP server: polylane** — your live Polylane workspace. You sign in through OAuth the first time Claude uses it.
- **MCP server: polylane-docs** — Polylane's public documentation. No sign-in.

A Polylane account and workspace are needed for the polylane server.

## Data and privacy

Both MCP servers are hosted by Polylane and receive the requests Claude makes to them. The polylane server reads and, when you ask, changes data in your Polylane workspace and connected tools. See the [privacy policy](https://polylane.com/privacy/) and [terms](https://polylane.com/terms/).

## Support

- [Documentation](https://docs.polylane.com/tools/plugins)
- [Support](https://polylane.com/developers/#support)
- [Security policy](SECURITY.md)

## License

MIT

# Polylane Agent Plugin

A cross-agent plugin and collection of Agent Skills for working with [Polylane](https://polylane.com) — the agent-powered production operations platform: connect your clouds, repositories, and observability tools; detect, investigate, and remediate production issues.

## Installing

These skills work with any agent that supports the Agent Skills standard, including Claude Code, Cursor, OpenAI Codex, Google Antigravity, OpenCode, and Pi.

### Claude Code

Install using the [plugin marketplace](https://code.claude.com/docs/en/discover-plugins#add-from-github):

```
/plugin marketplace add coreplanelabs/skills
/plugin install polylane@polylane
```

### Cursor

Install the **Polylane** plugin from the Cursor Marketplace once it is listed (this repo is the plugin — manifest in [`.cursor-plugin/`](.cursor-plugin/)), or add the MCP server directly:

[Add to Cursor](https://cursor.com/install-mcp?name=polylane&config=eyJ1cmwiOiJodHRwczovL21jcC5wb2x5bGFuZS5jb20vbWNwIn0=)

**Manual** — add this to your `mcp.json` (project `.cursor/mcp.json` or global `~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "polylane": {
      "type": "http",
      "url": "https://mcp.polylane.com/mcp"
    }
  }
}
```

The server uses OAuth 2.0 with dynamic client registration — on first use, Cursor opens your browser to sign in to Polylane and authorize the connection. No API keys or environment variables are needed.

The skills can also be added manually via **Settings > Rules > Add Rule > Remote Rule (Github)** with `coreplanelabs/skills`.

The Cursor plugin also ships a rule, [`rules/polylane.md`](rules/polylane.md), that applies when you use the Polylane platform, CLI, API or MCP server. It points the agent at the documentation and `--help`, because Polylane is newer than most models' training data.

### OpenAI Codex

Install the repository marketplace, then install the plugin:

```bash
codex plugin marketplace add coreplanelabs/skills --ref main
codex plugin add polylane@polylane
```

Restart the desktop app and start a new task so Codex loads the plugin's skills
and MCP servers. The Codex package manifest is at
`.codex-plugin/plugin.json`; the repository marketplace is at
`.agents/plugins/marketplace.json`.

### Google Antigravity

Install directly from this repository using the Antigravity CLI:

```bash
agy plugin install https://github.com/coreplanelabs/skills
```

Once listed in the Antigravity Partner Marketplace (`antigravity-plugins-partners`), it can also be installed from the Marketplace UI or via `agy plugin install polylane@antigravity-plugins-partners`. The Antigravity manifest is at [`.antigravity-plugin/plugin.json`](.antigravity-plugin/plugin.json) and its MCP server config is at [`mcp_config.json`](mcp_config.json).

### OpenCode and Pi

Neither has a plugin marketplace entry yet. Use [the skills CLI](#skills-cli) below, or copy the skill folders into the directory the [Clone / Copy](#clone--copy) table lists for each (`~/.config/opencode/skills/` and `~/.pi/agent/skills/`). The MCP server is registered the same way as for Cursor: add `https://mcp.polylane.com/mcp` as an HTTP server in the agent's MCP config.

### Skills CLI

Install using the [skills](https://skills.sh) CLI:

```
npx skills@1.7.1 add https://github.com/coreplanelabs/skills --full-depth --skill polylane polylane-cli
```

The root `SKILL.md` is a separate `polylane-connect` skill. `--full-depth` keeps
the installer searching for the two existing skills under `skills/`. To install
only the connection skill, use `--skill polylane-connect` instead.

### Gemini CLI

```bash
gemini extensions install https://github.com/coreplanelabs/skills
```

The extension registers both MCP servers and loads the two existing skills.
Use `/mcp auth polylane` when Gemini prompts for product authentication. The
documentation server needs no authentication. See [registry discovery](docs/registry-discovery.md)
for gallery listing requirements and validation limits.

### polylane setup

If you already have the [Polylane CLI](https://docs.polylane.com/tools/cli), it can wire your coding agents directly — installing the CLI skill and registering the MCP server:

```
polylane setup --agent claude --agent cursor
```

### Clone / Copy

Clone this repo and copy the skill folders into the appropriate directory for your agent:

| Agent | Skill Directory | Docs |
|-------|-----------------|------|
| Claude Code | `~/.claude/skills/` | [docs](https://code.claude.com/docs/en/skills) |
| Cursor | `~/.cursor/skills/` | [docs](https://cursor.com/docs/context/skills) |
| OpenCode | `~/.config/opencode/skills/` | [docs](https://opencode.ai/docs/skills/) |
| OpenAI Codex | `~/.codex/skills/` | [docs](https://developers.openai.com/codex/skills/) |
| Pi | `~/.pi/agent/skills/` | [docs](https://github.com/badlogic/pi-mono/tree/main/packages/coding-agent#skills) |

## Commands

Commands are user-invocable slash commands that you explicitly call. They ship in the Claude Code and Cursor plugins; Codex surfaces the same workflows as starter prompts on the plugin.

| Command | Description |
|---------|-------------|
| `/polylane:onboard` | Set up Polylane — account, workspace, integrations, and cloud accounts |
| `/polylane:investigate` | Investigate a production issue — logs, metrics, dependency graph, code, and recent changes |

## Skills

Skills are contextual and auto-loaded based on your conversation. When a request matches a skill's triggers, the agent loads and applies the relevant skill to provide accurate, up-to-date guidance.

| Skill | Useful for |
|-------|------------|
| polylane | The platform: connecting a stack, investigating production issues, checking production impact before shipping a change, the context graph, detection, remediation, REST API conventions, and the platform MCP with backend code execution |
| polylane-cli | The `polylane` CLI: auth, workspaces, investigating issues, querying services and logs, running agent tools, threads, and scripting patterns for agents |

## MCP Servers

This plugin includes Polylane's remote MCP servers:

| Server | URL | Purpose |
|--------|-----|---------|
| polylane | `https://mcp.polylane.com/mcp` | Query the workspace: context graph, telemetry across connected providers, code, and the full REST API |
| polylane-docs | `https://docs.polylane.com/mcp` | Search and read the Polylane documentation |

### Tools (`polylane` server)

| Tool | What it does |
| --- | --- |
| `search` | Find Polylane REST API operations and their schemas: tracked issues, investigation threads, context graph resources. |
| `execute` | Call any Polylane REST API operation the credential’s scopes allow: read, create, update and delete records, and for a workspace owner or admin, change members, API keys, integrations and billing. |
| `searchTools` | List the workspace's agent tools with their input schemas: live logs, metrics, traces, deployments, and the context graph. |
| `runTool` | Run one agent tool. Read-only by default; with write access and a session opt-in, write tools can create and comment on tickets, merge fix pull requests and change cloud resources. |
| `runCode` | Chain several agent tools in one TypeScript call, with the same read and write rules as `runTool`. |
| `reportFeedback` | Send a message about MCP friction to Polylane support. |

### What the servers can change

In plain words, with a credential that allows it, the `polylane` server can:

- **Send and post:** create, update and comment on issues in your connected tracker (such as Linear), update Sentry issues, and send feedback to Polylane support.
- **Publish code:** merge or close a Polylane fix pull request in your repository, or ask for changes on it.
- **Delete and archive:** delete memories, notes and other Polylane records, archive issues and fixes, and remove graph edges.
- **Change your cloud:** mute or unmute CloudWatch alarms and, through the provider tools your workspace allows (cloud APIs, kubectl), change cloud resources.
- **Change access:** through `execute`, a workspace owner's or admin's credential can add or remove members, create or revoke API keys and OAuth clients, connect or disconnect integrations and cloud accounts, and change billing.

It cannot pay or move money. Sign-in asks for read-only or read-write access; with read-only access every write is refused. Agent-tool writes also need the `x-polylane-allow-writes` session opt-in, and clients that support confirmation prompts ask before each write. The `polylane-docs` server only reads public documentation.

## Resources

- [Plugin docs](https://docs.polylane.com/tools/plugins) — install steps for Claude Code, Cursor, and OpenAI Codex
- [Polylane Documentation](https://docs.polylane.com) — model-readable; agent index at [`/llms.txt`](https://docs.polylane.com/llms.txt)
- [API Reference](https://api.polylane.com/v1/reference)
- [Polylane for coding agents](https://polylane.com/for-agents) — setup guide for connecting a coding agent
- [Polylane CLI](https://docs.polylane.com/tools/cli)
- [Security policy](SECURITY.md) — report a vulnerability privately through GitHub's advisory form; issues in the Polylane service itself are routed from there too

## Repository layout

| Path | What it holds |
|------|---------------|
| [`skills/`](skills/) | The two Agent Skills (`polylane`, `polylane-cli`), one folder each with its `SKILL.md` |
| [`commands/`](commands/) | The two slash commands (`onboard`, `investigate`) as Markdown prompts |
| [`rules/`](rules/) | The Cursor and Antigravity rule (`polylane.md`) that steers the agent to retrieve Polylane docs before acting |
| [`.claude-plugin/`](.claude-plugin/), [`.cursor-plugin/`](.cursor-plugin/), [`.codex-plugin/`](.codex-plugin/), [`.antigravity-plugin/`](.antigravity-plugin/), [`.agents/`](.agents/) | One manifest per agent, plus the marketplaces that list this plugin (see Publishing) |
| [`.mcp.json`](.mcp.json), [`mcp.json`](mcp.json), [`mcp_config.json`](mcp_config.json) | The MCP server registrations (Claude Code and Codex read `.mcp.json`, Cursor reads `mcp.json`, Antigravity reads `mcp_config.json`) |
| [`server.json`](server.json), [`glama.json`](glama.json), [`gemini-extension.json`](gemini-extension.json), [`SKILL.md`](SKILL.md) | Registry metadata, Gemini extension, and standalone connection skill; see [registry discovery](docs/registry-discovery.md) |
| [`assets/`](assets/) | Branding images the Cursor, Codex, and Antigravity listings show, from the brand kit's green-on-ink icon tile |

Privacy policy: <https://polylane.com/privacy/>

## Publishing

This repository contains the Polylane plugin manifests for four agent directories.
Each directory requires its own submission or listing process; files alone do not
confirm publication. See [registry discovery and publishing](docs/registry-discovery.md)
for the MCP Registry, Glama, Gemini CLI, Google Antigravity, and skills directories.

Each agent reads its own manifest:

| Agent | Manifest | Directory |
|-------|----------|-----------|
| Claude Code | [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json) + [`marketplace.json`](.claude-plugin/marketplace.json) | Claude plugin directory |
| Cursor | [`.cursor-plugin/plugin.json`](.cursor-plugin/plugin.json) | Cursor Marketplace |
| OpenAI Codex | [`.codex-plugin/plugin.json`](.codex-plugin/plugin.json) + [`.agents/plugins/marketplace.json`](.agents/plugins/marketplace.json) | Codex plugin directory |
| Google Antigravity | [`.antigravity-plugin/plugin.json`](.antigravity-plugin/plugin.json) + [`mcp_config.json`](mcp_config.json) | Antigravity Marketplace (`antigravity-plugins-partners`) |

Before a pull request, run `claude plugin validate --strict .`, `agy plugin validate .`, and the
validators each other directory provides for its own manifest.

For Claude directory submissions, bump the plugin version before resubmitting
the latest commit from this repository and the same plugin folder. Keep every
package install or runner command pinned to an exact version, including examples
in skills and documentation. CLI setup uses the pinned npm package. Branding images
are display-only: no command, skill, hook, or MCP server reads them.

Claude Code 2.1.281 or later is required to validate directory listing fields
such as `privacyPolicyUrl` without unknown-field warnings.

The Claude manifest supplies the directory icon, documentation, support, privacy,
and terms links. The directory icon sits in `.claude-plugin/`, where the
directory expects it.
The commands pre-approve local reads only (`Read`, `Glob`, `Grep`); shell commands
and web fetches follow the user's normal permission settings.

In the submission's Settings tab, enable **This plugin collects or transmits user
data** because both MCP servers receive remote requests. After a release merges,
use **Check for new commits**, then verify the version and commit on the Versions
tab. The Review tab can still show an older version that is with a reviewer.
The Listing tab records the original submission details; newer scans do not
refresh those historical values. Keep image file names out of this README,
commands and skills: the directory treats a named image as something the
plugin could run.

---
description: Get started with Polylane — sign in, pick a workspace, and check what is connected
argument-hint: "[what to connect, e.g. AWS and Datadog]"
---

# Get started with Polylane

Use the `polylane` skill bundled with this plugin and the Polylane platform MCP server.

1. **Sign in.** Call `searchTools` on the platform server. If the user is not signed in yet, Claude asks them to sign in through OAuth; let them finish, then try again.
2. **Pick a workspace.** List the workspaces the user can reach. If there is more than one, ask which to use.
3. **See what is connected.** List the workspace's connected clouds and tools, and the resources found so far. Resources in the graph mean the first sync worked.
4. **Suggest what to connect next.** Compare what is connected with what the user asked for in their arguments and what their project uses. A useful order is one cloud and one observability tool first, then the code host, then chat.
5. **Send them to the console to connect.** Connections are made in the Polylane console at https://console.polylane.com, which walks through each provider's sign-in or read-only role. The user enters sign-in details only on the provider's own pages, never in the chat.
6. **Check again** once they say they are done, and report what is connected and what is still missing.

Suggest a first step to finish: look at active issues, or ask for an overview of the infrastructure.

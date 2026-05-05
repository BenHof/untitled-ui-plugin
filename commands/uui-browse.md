---
description: Browse or search the Untitled UI React component catalog
argument-hint: "[search query — optional, e.g. 'modal', 'pricing table', 'sign in']"
---

# Browse Untitled UI components

You are helping the user explore the Untitled UI React catalog through the `untitledui` MCP server registered by this plugin.

## What to do

1. **Read the user's query.** The argument (if any) is the search term. If empty, treat this as "show me top-level categories or recent components".
2. **Call the catalog tool** on the `untitledui` MCP server (look for tools matching `mcp__untitledui__*` — typical names: `list_components`, `search_components`, `get_component`, etc.). Pick the one that matches the user's intent. Do not guess component names — query the server.
3. **If the server prompts for OAuth**, let the browser flow run and tell the user to complete the login. Do not abort.
4. **Summarize the results** in a tight list. For each component include:
   - Component name (as the catalog reports it)
   - One-line description
   - Tier (free vs PRO) if the server returns it
   - Any variant count
5. **Cap the list at ~15 items.** If there are more matches, say so and offer to refine.
6. **Suggest a next step** — usually `/uui-add <component-name>` to pull it into the project.

## Style

- Plain prose summary above the list, not a wall of markdown.
- Don't dump the full JSX of any component in this command — that's `/uui-add`'s job.
- If the user's query returns zero matches, suggest related terms from the catalog rather than apologizing.

## Failure modes

- **Auth not completed:** ask the user to finish the browser login, then re-run.
- **MCP server not connected:** tell the user the `untitledui` MCP server isn't reachable and to check that the plugin is installed and enabled.
- **Empty catalog response:** the server may be rate-limited or down — surface the raw error briefly.

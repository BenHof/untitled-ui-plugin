# untitled-ui

Connects Claude to the official [Untitled UI](https://www.untitledui.com/react) React MCP server so you can browse the catalog, pull components, drop in full page templates, and search the icon library — including PRO content after a one-time browser login.

## What's inside

- **MCP server** — `untitledui`, registered against `https://www.untitledui.com/react/api/mcp` over HTTP with OAuth 2.1 + PKCE. No API keys to manage.
- **Skill** — `untitled-ui`, activates whenever you ask Claude to use, search, or scaffold an Untitled UI component, template, or icon.
- **`/uui-browse [query]`** — list or search the component catalog.
- **`/uui-add <component> [variant] [path]`** — pull a named component into the current React project, install its deps, show a usage snippet.
- **`/uui-template [query|slug]`** — pull a full page template (sign-in, pricing, dashboard, etc.) — multiple files at once.
- **`/uui-icon <query>`** — search the Untitled UI icon library and either copy SVG inline or install `@untitledui/icons`.

## MCP tools used

The plugin wires up nine tools from the Untitled UI server:

- `list_components`, `search_components`
- `get_component`, `get_component_bundle`
- `get_page_templates`, `get_page_template_files`
- `search_icons`
- `authenticate`, `complete_authentication` (OAuth handshake)

The skill picks the right tool automatically based on what you're asking for.

## Installation

### Recommended: Claude Code CLI

```
claude mcp add untitledui --transport http https://www.untitledui.com/react/api/mcp
```

Then install this plugin alongside it:

```
claude plugin install ./untitled-ui-v0.2.1.plugin
```

Or install from this repo directly:

```
claude plugin install https://github.com/BenHof/untitled-ui-plugin
```

### Cowork / desktop app

Drag the `.plugin` file into Cowork to install. See "Known limitations" below for an OAuth caveat in this client.

## Authentication

The first time Claude tries to fetch PRO content, the MCP host opens an Untitled UI login page in your browser. Sign in, and the session refreshes itself from then on. You don't paste tokens into chat and you don't add anything to a `.env` file.

If you want to start fresh, sign out of Untitled UI in your browser — the next tool call will re-prompt.

## Known limitations

**Cowork desktop app — OAuth state cycling.** As of May 2026, the Cowork client periodically restarts MCP servers between turns. Because the Untitled UI MCP server holds the OAuth PKCE verifier in process memory, the verifier gets wiped before the user can paste the callback URL back, and `complete_authentication` returns "no OAuth flow in progress."

Workaround: install via the Claude Code CLI command above. The CLI keeps the MCP server in one long-lived process where OAuth state survives, and the browser handshake completes cleanly. You can still install this plugin in Cowork for the skill + slash commands — just point the MCP transport at the CLI-managed server.

If your Cowork session manages to authorize on the first try (no MCP cycling between messages), the in-app flow does work — it's a race condition, not a hard failure.

## Usage examples

```
/uui-browse pricing
/uui-browse modal

/uui-add SignInForm
/uui-add Button primary
/uui-add Table src/components/data-table

/uui-template pricing
/uui-template sign-in
/uui-template dashboard

/uui-icon arrow
/uui-icon menu
/uui-icon user
```

Or just ask in plain language — the skill picks it up:

> Add an Untitled UI sidebar with a search input and avatar.
> Show me the Untitled UI table variants.
> Drop in the Untitled UI pricing page template at /pricing.
> Find me an Untitled UI icon for "external link" and use it as inline SVG.

## Requirements

- A React project (Vite or Next.js work out of the box).
- Tailwind CSS configured. Untitled UI components are Tailwind-first.
- An Untitled UI account if you want PRO components, templates, or icon variants.

## Notes

- The skill won't fabricate names — it always queries the MCP catalog first via `search_components`, `get_page_templates`, or `search_icons`.
- For non-trivial components, the plugin defaults to `get_component_bundle` so dependencies come along for the ride.
- Files are written preserving the Untitled UI license header.
- Page templates list every file before writing so nothing gets overwritten silently.

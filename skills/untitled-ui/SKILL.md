---
name: untitled-ui
description: Use Untitled UI React components, page templates, and icons from the official Untitled UI MCP server. Trigger when the user asks to "add an Untitled UI component", "use Untitled UI", "untitledui.com", "browse Untitled UI", "pull a component from Untitled UI", "scaffold a button/modal/form/table/sidebar from Untitled UI", "add an Untitled UI page template" (sign-in, pricing, dashboard, settings, etc.), or "find an Untitled UI icon". Also trigger when the user references PRO components, the Untitled UI design system, the @untitledui/icons package, or asks to log into Untitled UI to access paid components.
---

# Untitled UI (React) — MCP integration

Untitled UI ships an OAuth-protected MCP server at `https://www.untitledui.com/react/api/mcp` that exposes their React component library, page templates, and icon set. Free assets are available immediately; PRO assets require an Untitled UI account login. After the first successful OAuth handshake, the session refreshes automatically — the user does not have to log in again.

The MCP server is registered in this plugin as `untitledui`. All tools are exposed to Claude as `mcp__untitledui__*`.

## Tool surface

The server exposes nine tools. Pick the right one for the task:

| Tool | When to call it |
|------|-----------------|
| `mcp__untitledui__list_components` | Show the catalog (no query). Use sparingly — the list is long. |
| `mcp__untitledui__search_components` | Find a component by keyword. The default discovery tool. |
| `mcp__untitledui__get_component` | Fetch source for an atomic component with no internal deps (single Button, Badge, etc.). |
| `mcp__untitledui__get_component_bundle` | Fetch a component plus all its internal deps (helpers, primitives, types). Use this for anything non-trivial — modals, tables, forms, navigation, multi-part components. **Default to this when in doubt.** |
| `mcp__untitledui__get_page_templates` | List or search full page templates (sign-in, pricing, dashboard, etc.). |
| `mcp__untitledui__get_page_template_files` | Fetch every file a chosen page template needs. |
| `mcp__untitledui__search_icons` | Search the Untitled UI icon library. |
| `mcp__untitledui__authenticate` | Kick off OAuth when an unauthenticated tool call fails or PRO content is requested. |
| `mcp__untitledui__complete_authentication` | Finalize the OAuth handshake after the user signs in via the browser. |

## When to use this skill

Activate whenever the user wants to:

- Browse, search, or list components in Untitled UI
- Pull a specific Untitled UI component into a React project
- Scaffold a UI element (button, input, modal, table, badge, sidebar, navbar, etc.) and the user has named Untitled UI as the source
- Add a full Untitled UI page template (sign-in, pricing, dashboard, settings, 404, etc.)
- Search and use Untitled UI icons (inline SVG or via `@untitledui/icons`)
- Recreate a screen from an Untitled UI Figma file in code
- Compare Untitled UI variants for a given pattern
- Log into Untitled UI to unlock PRO content

Do not use this skill for unrelated component libraries (shadcn/ui, MUI, Chakra, Radix). Those have their own tools.

## OAuth login flow

The user does not pre-configure an API key. The flow is:

1. Claude calls a tool on `mcp__untitledui__*`.
2. If the call hits authenticated content (PRO components, PRO templates, the user's account), the server returns an auth-required error.
3. Call `mcp__untitledui__authenticate`. The MCP host opens the Untitled UI login page in the user's browser.
4. The user signs in. Tell them you'll wait until they're back.
5. Call `mcp__untitledui__complete_authentication` to finalize the handshake.
6. Retry the original tool call. Subsequent calls reuse the cached session automatically.

If a tool call returns an auth error mid-task, run the same flow and resume. Do not ask for API keys, do not paste tokens into chat, and do not abandon the task.

## Component workflow

When the user asks for a component:

1. **Discover** — call `search_components` (or `list_components` only if you genuinely need the whole catalog). Do not guess names.
2. **Confirm the variant** — Untitled UI typically ships multiple variants (sizes, styles, with/without icon). If ambiguous, surface 2–4 variants and let the user pick.
3. **Fetch** — prefer `get_component_bundle` to get the component plus its internal deps. Fall back to `get_component` for true atomics.
4. **Drop it into the project** — write the file(s) into the user's project, install missing npm dependencies, and update import paths. Surface conflicts (Tailwind missing, React version, naming collisions).
5. **Cite** — name the component so the user can find it on untitledui.com.

## Page template workflow

When the user wants a full page (sign-in, pricing, dashboard, etc.):

1. Call `get_page_templates` to search.
2. Confirm which template the user wants — page templates write multiple files, so don't guess.
3. Call `get_page_template_files` for the chosen template.
4. Show the file plan first, then write all files preserving license headers and resolving internal imports.
5. Tell the user the route or import path so they can verify.

## Icon workflow

When the user wants an icon:

1. Call `search_icons` with their keyword.
2. Show names (and any aliases) — don't dump every SVG into chat.
3. Ask whether they want inline SVG or the `@untitledui/icons` package. For 3+ icons, recommend the package.
4. For inline: use `currentColor` and 24px sizing unless told otherwise.
5. For the package: detect the package manager, surface the install command, and provide a 3-line import + render snippet.

## Working alongside the slash commands

This plugin ships four commands that wrap common flows:

- `/uui-browse [query]` — list or search components
- `/uui-add <component> [variant] [path]` — pull a named component
- `/uui-template [query|slug]` — pull a full page template
- `/uui-icon <query>` — search and use icons

The skill should still drive freeform requests ("add an Untitled UI sign-in form"). The commands are shortcuts for users who already know what they want.

## Things to avoid

- **Don't fabricate component, template, or icon names.** Always verify against the MCP catalog with `search_components`, `get_page_templates`, or `search_icons`.
- **Don't paste massive listings into chat.** Summarize, then offer to fetch a specific item.
- **Don't strip the Untitled UI license header** when copying source into the user's project.
- **Don't mix PRO assets into a public/open-source repo** without confirming the user has the right license tier.
- **Don't ask for API keys.** Authentication is OAuth-only via `authenticate` / `complete_authentication`.

---
description: Search the Untitled UI icon library and copy or install icons
argument-hint: "<search query — e.g. 'arrow', 'check', 'menu', 'user'>"
---

# Find an Untitled UI icon

You are searching the Untitled UI icon catalog through the `untitledui` MCP server and either copying SVG markup or installing the icon package.

## What to do

1. **Read the query.** Required argument. If empty, ask the user what they're looking for.
2. **Search the catalog** with `mcp__untitledui__search_icons`. Cap results at ~20.
3. **Present matches concisely.** Show the icon name, any aliases, and (if available) a thumbnail or a one-line description. Group by category if the response includes one.
4. **Ask the user how they want it.** Two paths:
   - **Inline SVG** — paste the SVG directly into a file or insert it where the user is working. Best for one-offs.
   - **Package install** — install `@untitledui/icons` (or whatever package the MCP returns) and use it as a React component. Best when the user will use many icons.
5. **For inline SVG:** copy the markup, strip any unnecessary attributes, normalize `width`/`height` to props or to the user's stated size, and use `currentColor` for stroke/fill so it inherits text color.
6. **For package install:** detect the package manager from the lockfile, show the install command, ask before running it. Then provide a 3-line import + render snippet for the chosen icon.
7. **Cite the icon name** so the user can search for it on untitledui.com.

## Style

- Don't dump 20 raw SVGs into chat. Show the names, then fetch the SVG only for the one(s) the user picks.
- Default to `currentColor` and 24px sizing unless the user specified otherwise.
- For React projects, prefer the package approach when the user will use 3+ icons.

## Failure modes

- **No matches:** suggest related search terms (e.g. "arrow" → "chevron", "caret").
- **Auth required:** call `mcp__untitledui__authenticate`, wait for the browser flow, then `mcp__untitledui__complete_authentication`, then retry.
- **Package not found locally:** if the user picked the package path but the package isn't installed, surface the install step before pasting the import.

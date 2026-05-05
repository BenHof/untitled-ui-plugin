---
description: Pull an Untitled UI React component into the current project
argument-hint: "<component name> [variant] [target path]"
---

# Add an Untitled UI component to the project

You are pulling a component from the `untitledui` MCP server into the user's React project.

## What to do

1. **Parse the argument.** First token is the component name (as it appears in the Untitled UI catalog). Optional second token is the variant. Optional third token is a target path. If the user's invocation is ambiguous, ask one clarifying question — don't guess.
2. **Resolve the component name.**
   - If the name is exact, skip search.
   - Otherwise call `mcp__untitledui__search_components` with the user's input and confirm the match. If the name doesn't match anything, offer the closest 3 results before continuing.
3. **Fetch the source.** Choose based on dependency footprint:
   - Use `mcp__untitledui__get_component_bundle` by default — it returns the component plus everything it depends on (helper files, primitives, types). This is the right call for most non-trivial components (modals, tables, forms, sidebars).
   - Use `mcp__untitledui__get_component` only for atomic components (a single Button variant, a Badge, etc.) where you're confident there are no internal deps.
   - If you guess wrong and `get_component` returns imports that don't resolve, switch to `get_component_bundle` and re-fetch.
4. **Handle OAuth.** If the component is PRO and the user isn't authenticated, call `mcp__untitledui__authenticate`, walk the user through the browser flow, then call `mcp__untitledui__complete_authentication` and retry. Do not ask for an API key.
5. **Inspect the project.**
   - Confirm the project is a React project (look for `package.json`, `tsconfig.json`, framework-specific config like `next.config.*`, `vite.config.*`, etc.).
   - Check Tailwind setup. Untitled UI components assume Tailwind. If Tailwind is missing or on a version that conflicts, surface this to the user before writing files.
   - Pick a target directory. Defaults: `src/components/ui/` for Vite, `components/ui/` for Next.js. Honor an explicit target path argument if provided.
6. **Write the component file(s).** Preserve the Untitled UI license header. The bundle response will include every file needed — write them all, resolve imports between them, and warn the user if any path collides with an existing file.
7. **Install missing npm dependencies.** Detect the user's package manager (`pnpm-lock.yaml` → pnpm, `yarn.lock` → yarn, otherwise npm). Show the command, ask before running it. Untitled UI components commonly need `tailwind-merge`, `clsx`, `react-aria-components`, or `@untitledui/icons` — surface those explicitly.
8. **Show a usage snippet.** A 3–8 line import + render example so the user can drop it into a page.
9. **Cite the component.** End with the component name and a link back to its Untitled UI page if the MCP server returns one.

## Style

- Be concise. The user wants the component in their codebase, not a tutorial.
- Confirm before overwriting an existing file at the target path.
- Don't run `npm install` without user consent.
- For multi-file bundles, list every file that will be written before doing it.

## Failure modes

- **Component not found:** offer the 3 closest matches from `search_components` and ask the user to pick.
- **Auth required:** run `mcp__untitledui__authenticate`, wait for the OAuth flow, then `mcp__untitledui__complete_authentication`, then retry once.
- **Project isn't React:** stop and explain — Untitled UI is React-only via this MCP.
- **Tailwind missing:** stop and explain that the component will not render correctly without Tailwind set up.
- **`get_component` returned unresolved imports:** retry with `get_component_bundle`.

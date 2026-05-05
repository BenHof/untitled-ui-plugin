---
description: Pull a full Untitled UI page template (sign-in, pricing, dashboard, etc.) into the project
argument-hint: "[search query — e.g. 'pricing', 'sign in', 'dashboard'] OR <template slug>"
---

# Add an Untitled UI page template

You are pulling a full page template — multiple files, often with layout + sub-components — from the `untitledui` MCP server into the user's React project.

## What to do

1. **Parse the argument.**
   - If it looks like a search query (free text, no exact slug), call `mcp__untitledui__get_page_templates` with that query and present matches.
   - If it looks like a known slug, skip search and go straight to fetching files.
2. **List or search templates** with `mcp__untitledui__get_page_templates`. Present up to ~10 matches with name, one-line description, and PRO/free tier.
3. **Confirm which template to install.** Ask the user to pick one if more than one matches. Do not install without confirmation — page templates write multiple files.
4. **Fetch the file bundle** with `mcp__untitledui__get_page_template_files` for the selected template. This returns every file the template needs (page, sub-components, hooks, styles).
5. **Handle OAuth.** If the server returns an auth error, run `mcp__untitledui__authenticate`, walk the user through the browser flow, then call `mcp__untitledui__complete_authentication` and retry. Do not ask for an API key.
6. **Inspect the project.**
   - Confirm React. Detect framework (Next.js app router vs pages router vs Vite).
   - Confirm Tailwind is set up. If not, stop and explain.
   - Pick a target directory:
     - Next.js app router → `app/<template-slug>/`
     - Next.js pages router → `pages/<template-slug>.tsx` + `components/<template-slug>/`
     - Vite → `src/pages/<template-slug>/` or `src/routes/<template-slug>/`
   - Honor an explicit target path if the user provided one.
7. **Show the file plan before writing.** List every file that will be created/modified and let the user approve.
8. **Write all files.** Preserve license headers. Resolve internal imports so they point at the new locations.
9. **Install missing npm dependencies.** Detect package manager from the lockfile. Show the command, ask before running.
10. **Show how to navigate to the new route** (URL or import) so the user can verify it renders.
11. **Cite the template** by name and link if the server returned one.

## Style

- Be explicit about file count up front. Page templates can drop 5–15 files.
- Confirm before overwriting existing files at any target path.
- Don't run install commands without consent.

## Failure modes

- **Auth required:** call `mcp__untitledui__authenticate`, wait for the user to finish in the browser, then `mcp__untitledui__complete_authentication`, then retry.
- **Template not found:** offer the closest 3 matches.
- **Project isn't React:** stop and explain — Untitled UI templates are React-only.
- **Tailwind missing:** stop and explain — templates won't render correctly without Tailwind.
- **File conflicts:** list every existing file that would be overwritten and require explicit confirmation per file or a single "overwrite all" decision.

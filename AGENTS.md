You are able to use the Svelte MCP server, where you have access to comprehensive Svelte 5 and SvelteKit documentation. Here's how to use the available tools effectively:

## Available MCP Tools:

### 1. list-sections

Use this FIRST to discover all available documentation sections. Returns a structured list with titles, use_cases, and paths.
When asked about Svelte or SvelteKit topics, ALWAYS use this tool at the start of the chat to find relevant sections.

### 2. get-documentation

Retrieves full documentation content for specific sections. Accepts single or multiple sections.
After calling the list-sections tool, you MUST analyze the returned documentation sections (especially the use_cases field) and then use the get-documentation tool to fetch ALL documentation sections that are relevant for the user's task.

### 3. svelte-autofixer

Analyzes Svelte code and returns issues and suggestions.
You MUST use this tool whenever writing Svelte code before sending it to the user. Keep calling it until no issues or suggestions are returned.

### 4. playground-link

Generates a Svelte Playground link with the provided code.
After completing the code, ask the user if they want a playground link. Only call this tool after user confirmation and NEVER if code was written to files in their project.

## Learned User Preferences

- Prefer npm granular access tokens (in `~/.npmrc` or `NPM_CONFIG_TOKEN`) for publishing and CI; interactive `npm login` sessions are short-lived (~2 hours).
- Do not put `npm login` in `package.json` publish scripts (interactive, poor for CI, does not extend session lifetime).
- Prefer parent-scoped `:global` (e.g. `.host :global(child)`) over bare `:global(...)` so library CSS does not leak into consumer apps.
- Prefer CSS variables, `@layer`, and stable hook classes for consumer theming/overrides; avoid relying on Tailwind utilities in published components (Tailwind is only a devDependency). Use `var(--external-token, local-fallback)` so optional token packs (e.g. Open Props) stay optional without a peer dep.
- For attachment helpers with overloads, model `string | Snippet<[]>` as a field-level union on one overload; TypeScript does not distribute unions across overloads—keep a second overload only for correlated `Snippet<[A]>` with `args`.
- On public hosts, spread attrs/rest before merging `class` so a consumer `class` does not wipe library hook classes.
- Do not treat Svelte MCP docs as authoritative for SvelteKit 3; use Kit 3 migration/docs (e.g. next.svelte.dev) instead.
- Keep CSS that styles nested `{#snippet}` content compiler-visible so unused-selector stripping does not drop those rules.

## Learned Workspace Facts

- This package is `@jrmoynihan/common`, a Svelte library built into `dist/` via `svelte-package`. Run `bun run package` (svelte-kit sync + svelte-package) before `bun publish` so the tarball includes a fresh build; `bun publish` packs the tree but does not replace that step.
- In `src/lib/index.ts`, TypeScript often does not resolve named type exports from `.svelte` in `.ts` files; use `ComponentProps<typeof Component>` and/or re-export types from `.ts` modules. A bare helpers side-effect import is unnecessary (named re-exports cover the API; ambient decls there are not real package globals).
- Published `src/lib` must use relative imports; `package.json` `"imports"` (`#` aliases) are not rewritten by `svelte-package` and leak into `dist`, breaking downstream consumers. Keep `#` aliases in `src/routes` only.
- Kit 3 config lives on the Vite `sveltekit()` plugin (no `svelte.config.js`); package-internal aliases use `package.json` `"imports"`; `tsconfig.json` extends `$app/tsconfig`. If Vite reports `Tsconfig not found $app/tsconfig`, Kit 2 is likely still resolved in `node_modules`—re-sync deps to Kit 3; do not revert the extend path.
- Do not statically import Kit 3-only virtual modules such as `$app/manifest` from published library code; Kit 2 consumers cannot resolve them. Prefer `import.meta.glob` or Kit-2-safe APIs. Declaring `@sveltejs/kit` as a peerDep documents Kit usage but does not make `$app/manifest` resolve on Kit 2 (Kit 3’s node_modules peer-dep check is about remote functions, not `$app/manifest`).
- `$app/env` is the Kit 3 name; published library code should use `esm-env` (`BROWSER`) instead of `$app/env` / `$app/environment` for browser checks.
- `@sveltejs/kit` is a Kit 3 peerDependency (`^3.0.0-next.0`); that requirement breaks Kit 2 consumers, so shipping it warrants a **major** semver publish bump. Consumers (including plate-design-tool) are expected to migrate to Kit 3. Remaining `$app/navigation`, `$app/state`, and `$app/paths` still need Kit. Published code still avoids `$app/manifest` / `$app/env` so the graph stays packaging-safe.
- Navigation auto-links should use the layout path, not `page.url` / `page.route.id` (leaf); hover preload can retarget the current URL and unmount or empty the nav.
- `Table` targets semantic `<table>`-style APIs; `DataGrid` targets richer grid UIs (sorting, filtering, optional virtualization)—different components on purpose.
- Local-storage helpers take branded `StorageKey` arguments (cast keys, e.g. `'user_prefs' as StorageKey`).
- CSS anchor positioning for attached tooltips is separate from the Popover API: MDN does not describe Popover as setting an implicit CSS `anchor-name`; the anchor element needs a proper `anchor-name` and tooltip CSS must reference it (e.g. `anchor(var(--name) …)`).
- `AttachedTooltip` public arrow theming uses `--tooltip-arrow-size` / `--tooltip-arrow-width` / `--tooltip-arrow-height` / `--tooltip-arrow-cushion` / `--tooltip-arrow-offset` / `--tooltip-arrow-color`; keep structural arrow placement independent of tip layout knobs like `--tooltip-place-items`.

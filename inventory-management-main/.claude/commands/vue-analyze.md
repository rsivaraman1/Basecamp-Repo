# Vue Component Analyzer

Analyze Vue 3 component(s) for performance issues and code reuse opportunities using the vue-analyzer skill.

**Target**: $ARGUMENTS (defaults to `client/src/` if not specified)

## Steps

1. **Identify components to analyze**
   - If a specific file or directory is given in $ARGUMENTS, use that
   - Otherwise scan all `.vue` files under `client/src/`

2. **Read each component** and check for:

   **Performance**
   - Computed properties vs methods (derived state should always be computed)
   - Unnecessary reactivity (`ref`/`reactive` on constants)
   - `v-for` without stable keys (never use array index as key)
   - Unthrottled event listeners (`@scroll`, `@resize`, `@mousemove`)
   - Heavy inline template expressions that should be computed
   - Components too large to re-render efficiently — flag for splitting

   **Code Reuse**
   - Duplicated setup logic across components → extract to `composables/`
   - Repeated template markup → extract to child components
   - Prop drilling 3+ levels deep → suggest `provide/inject` or composable
   - Multiple components calling the same API endpoint → centralize
   - Magic values / inline styles repeated across files → CSS variables

   **Code Quality**
   - Props without type annotations
   - Direct prop mutation instead of emitting events
   - `$parent` / `$root` access (tight coupling)
   - Deep watchers on large reactive objects

3. **Report findings** per component:
   - List issues with specific fix suggestions
   - Assign priority: High / Medium / Low

4. **Summarize**:
   - Top 3 highest-impact changes
   - New composables to create (with suggested filenames)
   - New child components to extract (with suggested filenames)

5. **If asked to apply fixes**: delegate all `.vue` edits to the **vue-expert** subagent

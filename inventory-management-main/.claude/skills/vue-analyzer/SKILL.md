---
name: vue-analyzer
description: Analyzes Vue 3 component structure and suggests optimizations for performance and code reuse. Use when asked to audit, optimize, or review Vue components.
---

# Vue Component Analyzer

This skill audits Vue 3 components for performance issues and code reuse opportunities. Apply it to any `.vue` file or directory of components.

## What to Analyze

### 1. Performance
- **Computed vs methods**: Data derived from reactive state should be `computed`, not recalculated in `methods` or templates
- **Unnecessary reactivity**: `ref`/`reactive` on values that never change should be plain constants
- **Watch over-use**: `watch` with no `{ lazy: true }` on expensive operations fires on mount unnecessarily; prefer `watchEffect` or `computed`
- **v-for without key**: Always flag missing or index-based keys — causes full list re-renders
- **Unthrottled event handlers**: `@scroll`, `@resize`, `@mousemove` without debounce/throttle
- **Heavy template expressions**: Inline function calls or filters in templates that should be computed properties
- **Component granularity**: Large components that re-render entirely when only a small section changes — suggest splitting

### 2. Code Reuse
- **Duplicated logic across components**: Identical or near-identical `setup()` blocks, fetch patterns, or state management — extract to a composable in `composables/`
- **Inline styles / magic values**: Colors, sizes, z-indexes repeated across components — suggest design tokens or CSS variables
- **Copy-pasted template blocks**: Recurring markup patterns (cards, rows, modals) that should be extracted into child components
- **Prop drilling**: Data passed 3+ levels deep — suggest `provide/inject` or a shared composable
- **Repeated API call logic**: Multiple components fetching the same endpoint — centralize in a composable

### 3. Code Quality
- **Missing `defineProps` types**: Props without type annotations hide bugs
- **Mutable prop usage**: Components mutating props directly instead of emitting events
- **`$parent` / `$root` access**: Tight coupling that breaks encapsulation
- **Unregistered components**: Components used in template but not imported
- **Deep watchers on large objects**: `{ deep: true }` on arrays/objects with many fields is expensive

## Output Format

For each component analyzed, produce:

```
### ComponentName.vue

**Performance issues**
- [issue] → [specific fix with code example if non-obvious]

**Code reuse opportunities**
- [pattern] → [where to extract it and what to name it]

**Code quality**
- [issue] → [fix]

**Priority**: High / Medium / Low
```

End with a **Summary** section:
- Total components analyzed
- Top 3 highest-impact changes
- Suggested new composables to create (with proposed filenames)
- Suggested new child components to extract (with proposed filenames)

## How to Run

1. Identify the target: a single file, a directory, or the entire `client/src/` tree
2. Read each `.vue` file
3. Apply the checks above
4. Report findings grouped by component, then summarize
5. If asked to apply fixes, delegate `.vue` edits to the **vue-expert** subagent

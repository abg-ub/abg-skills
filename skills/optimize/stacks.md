# Stack guidance

## JavaScript and TypeScript

- Replace repeated searches with a Set or Map when the lookup volume warrants it. A Map built from pairs keeps the last duplicate key, while find returns the first. Preserve the original rule.
- Keep nullish defaults distinct from falsy defaults. Prefer inferred local types while preserving public types and runtime validation.

## React

- Derive display values from props and state during render. Remove effects that only copy them into state. Keep synchronization with external systems.
- Inline presentational fragments that merely forward props. Check keys, focus, hook order and state reset behavior before moving a child into its parent. Keep local updates local.
- Profile expensive renders before adding memoization. Check whether moving state closer to its consumers removes the work.

## Next.js

- Identify the router first. In the App Router, keep interactive client boundaries narrow. Avoid pulling server dependencies or private data into the browser to merge components.
- Check for sequential independent reads and duplicate requests. Account for existing deduplication, caching, authorization, freshness and streaming before changing data flow.

## Python

- Prefer built-ins and straightforward comprehensions. Stream large inputs when consumed once. Preserve eager evaluation when callers depend on repeated iteration, immediate errors or side effects.
- Avoid rebuilding invariant collections inside loops. Check mutability and object lifetime before sharing results.

## Django

- Trace queryset evaluation through templates and serializers. Measure queries with multiple parent rows. Consider select_related for single-valued relations and prefetch_related for collections actually consumed.
- Use exists or count when only that answer is needed. If the rows are needed too, check whether reusing an evaluated queryset saves a round trip.
- Preserve permissions, ordering and transaction boundaries. Check save hooks and signals before replacing individual writes with bulk operations.

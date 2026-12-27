---
name: optimize
description: Simplify existing code and improve application performance while preserving behavior. Use when asked to optimize code, reduce overengineering or line count, merge unnecessary components, or remove redundant work.
---

# Optimize

Choose the shortest idiomatic implementation that a maintainer can easily follow. Keep the current code when a rewrite would only change style.

## Set the scope and baseline

- Edit the requested target directly unless the user asks for review only. With no target, use the current changes, including staged, unstaged and relevant new files. If there are no changes or no usable diff, ask what to optimize.
- Read callers and tests to understand observable behavior. Limit edits to the target and necessary integration changes. Preserve unrelated work, public contracts, UI, accessibility, error handling and side effects.
- Identify the language, framework and version from project files. Follow local conventions. For the stacks below, use the relevant sections of [stack guidance](stacks.md). For others, apply the same principles using native idioms.
- Capture the starting state of affected files before editing, including user changes. Record relevant counts and reproduce the workload before making performance comparisons.

## Simplify

- Trace the main path from input to result. Remove pass-through layers, redundant branches, duplicate transformations, speculative configuration and state that can be derived directly. Prefer existing primitives and standard libraries.
- Check references, framework discovery, external exports and import side effects before deleting unused code, files or imports. Remove obsolete wiring after inlining.
- Collapse one-use helpers or components that only forward data or split one responsibility across files. If three pieces fit naturally in about 200 formatted lines, try reading them as one. Keep boundaries that protect reuse, state lifetime, independent rendering, isolation or clarity. Avoid splitting or merging solely to hit a line count.
- Keep names descriptive and control flow obvious. Avoid dense expressions, formatting tricks, weakened types and abstractions that cost more to understand than the duplication they remove.

## Improve performance

Look first for repeated I/O, unnecessary renders, repeated scans and oversized data transfers. Eliminate obvious waste directly when semantics are clear. Check ordering, duplicate inputs, empty values and failure paths.

For significant changes, compare the same representative workload before and after. Use query counts, render counts, memory or repeated timings as appropriate. Accept extra lines when measured gains justify the maintenance cost. Skip speculative caching, concurrency or other complexity when evidence is missing or inconclusive.

## Verify and report

Run relevant tests, lint, type checks and builds where available. Exercise affected edge cases and UI interactions. When coverage is thin, compare old and new results on representative inputs. Review the final diff for regressions and scope creep.

Summarize changes and checks briefly. Report verified before/after counts across the same scope, including deleted and added files. Separate code reduction from runtime gains. State any failed or missing checks and unmeasured performance effects. If no worthwhile change exists, say why.

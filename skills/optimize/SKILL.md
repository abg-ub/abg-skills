---
name: optimize
description: Simplify existing code and improve application performance while preserving behavior. Use when asked to optimize code, reduce overengineering or line count, merge unnecessary components, or remove redundant work.
---

# Optimize

Choose the simplest change that delivers a verified benefit. Apply only relevant checks. When comparing versions of this skill, follow [independent evaluation](evaluation.md) before running either version.

## Set the scope and baseline

- Edit the requested target directly unless the user asks for review only. With no target, use the current changes, including staged, unstaged and relevant new files. If there are no changes or no usable diff, ask what to optimize.
- Read callers and tests to understand observable behavior. Limit edits to the target and necessary integration changes. Preserve unrelated work, public contracts, UI, accessibility, error handling and side effects.
- Identify the language, framework and version from project files. Follow local conventions. Consult [stack guidance](stacks.md) for JavaScript, TypeScript, React, Next.js, Python and Django. For others, apply the same principles using native idioms.
- Record the baseline revision and snapshot affected working files and the starting diff, including relevant untracked files. Compare against this baseline to exclude pre-existing changes from reported gains.
- Define observable pass criteria before editing. Include relevant outputs, ordering, permissions, errors, retry and cancellation semantics, and user feedback. Use existing project budgets or a testable invariant such as one retained controller per active job.

## Decide before editing

Rank opportunities by evidence, frequency, user impact and regression risk. When comparable, prioritize unbounded retention, redundant I/O, repeated computation, renders, allocations and bundle overhead. For readability tasks, identify decisions, branches or ownership layers that can disappear. Skip unrelated profiling.

Compare the status quo, smallest local fix and any credible larger alternative against the same workload and acceptance criteria. Weigh expected benefit, evidence, maintenance cost and regression risk. Count added responsibilities, shared APIs, dependencies, state transitions and cleanup paths. Treat line counts as context. A sentence suffices for a straightforward fix.

Choose the simplest viable option. Explain which requirement a local fix cannot meet before adding a shared API or dependency. For runtime changes, capture the baseline measurement first. Use [measurement guidance](measurements.md) for benchmarks, retention or latency claims.

## Simplify

- Trace the main path from input to result. Remove pass-through layers, redundant branches, duplicate transformations, speculative configuration and state that can be derived directly. Prefer existing primitives and standard libraries.
- Check references, framework discovery, external exports and import side effects before deleting unused code, files or imports. Remove obsolete wiring after inlining.
- Collapse one-use helpers or components that only forward data or split one responsibility across files. If three pieces fit naturally in about 200 formatted lines, try reading them as one. Keep boundaries that protect reuse, state lifetime, independent rendering, isolation or clarity. Avoid splitting or merging solely to hit a line count.
- Keep names descriptive and control flow obvious. Avoid dense expressions, formatting tricks, weakened types and abstractions that cost more to understand than the duplication they remove.

## Check affected callers and resources

Before changing a shared component, hook, utility or service, list affected callers. Trace the cost to consumers that never use the new behavior. Check common operations for extra scans, subscriptions, allocations, requests and duplicate callbacks. Test representative unrelated consumers alongside the target. Record residual compatibility risks and the simplest rollback.

For asynchronous or long-lived work, trace ownership and release of timers, listeners, subscriptions, controllers, pending requests and registry entries.

- Exercise applicable exits including success, rejection, failure, timeout, cancellation, dismissal, eviction, retry, replacement, unmount and account changes. Verify cleanup happens once and inspect pending work after cancellation.
- Repeat work with a control group of active jobs. After the rest settle, compare retained entries with the starting baseline plus active jobs. Where supported, overlap jobs and replace one under the same key. Check independent cancellation and ensure late results cannot publish stale data or invalidate newer work.
- For polling, measure requests alongside detection and visibility delay. Test long waits, slow responses and unintended overlap. Check hidden tabs, reconnects and missed events where relevant. Preserve freshness and notifications.

## Verify and stop

Run relevant tests, lint, type checks and builds where available. Exercise failure paths and affected interactions. Review the final diff against the starting snapshot. Remove speculative edits from this pass while preserving pre-existing work.

Once the target is verified, stop when further changes would merely alter style, fall within measurement noise, expand scope without evidence or cost more to maintain than their demonstrated benefit warrants. Leave code unchanged if no improvement qualifies. If the target remains unmet, investigate the next supported cause within scope. State any blocker and remaining gap.

## Report briefly

Lead with the measured outcome. Omit irrelevant items.

- **Result** — before → after, units, measurement endpoint and relevant unchanged metrics.
- **Finding** — baseline, workload and observed problem.
- **Decision** — smallest viable fix, alternative considered and reason for the choice.
- **Cost** — net lines separately for production, tests and configuration over the same file set, files added or removed, new APIs or dependencies and operational or maintenance burden. Label overlapping counts. Include implementation and verification time only when recorded and useful. Never infer effort from line counts.
- **Verification** — reproduction command or fixture, coverage added separately from checks run, failures, skipped checks and limitations.
- **Stopping point** — why the benefit warrants the cost, criteria met or remaining gap, unmeasured effects and whether evidence justifies further work.

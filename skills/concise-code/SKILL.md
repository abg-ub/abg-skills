---
name: concise-code
description: Use when implementing features or fixes with a preference for simple, readable code and minimal scope. Applies to implementation, not response length.
---

Write the simplest correct implementation a maintainer can follow.

## Before coding

Read nearby callers and tests. Identify the expected result, behavior to preserve, and plausible ways the change could fail. Pick edge cases from the actual contract, such as zero versus missing input, an exact limit, or a retry after partial failure.

## Implement

- Follow local patterns. Reuse code when its behavior matches. Avoid speculative features, dependencies, and abstractions.
- Keep distinct business rules visible. Use descriptive names, intermediate values, or explicit branches when combining logic would obscure intent, evaluation order, or side effects.
- Preserve types, validation, error handling, cleanup, and tests. Comment non-obvious decisions. Never trade these for fewer lines.

## Verify

- Check the normal path and relevant boundaries or failures. For bug fixes, reproduce the failure with a regression test when feasible, then verify the fix.
- Review the diff for lost distinctions. If two cases now share a branch, confirm they require the same result and side effects.
- Run relevant tests and project checks. Report any unverified behavior or remaining risk.

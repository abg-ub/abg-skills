# Match evidence to the claim

Compare identical workloads under equivalent conditions. Count operations directly. Keep simulated time separate from wall-clock time. For real timing claims, repeat trials and report sample size, median and spread. Warm up where appropriate and separate cold and warm runs when meaningful.

## Resource retention

Start with settled resource counts and active controls as described in the skill. Distinguish cumulative registrations from live listeners and temporary allocations from retained objects.

For memory claims, warm up, repeat equivalent batches using the same garbage collection procedure, compare retained heap bytes or object counts and inspect retaining paths. Report only the units observed. If profiling is unavailable or disproportionate, report resource counts and explicitly leave byte savings unquantified. Keep sensitive heap dumps outside the repository.

## User-visible latency

Define start and end events in advance. For a feed, distinguish submission accepted, backend publication, client detection, feed query completion and the post becoming visible. Measure through the visible outcome in a representative app environment using authorized test data. Pair request counts with latency to expose polling tradeoffs. If the probe ends at a callback, name that endpoint and leave rendering latency unclaimed.

## Reproduction

Record the baseline revision and relevant local changes, working directory, command, input size, test data or generator, mocks, clock type, expected result and units. Keep this recipe with the fixture or in the report so it works without chat history or temporary files.

Use existing test infrastructure. Keep a focused regression test or reusable fixture when it protects meaningful behavior or guides future decisions. Remove temporary probes, generated output and sensitive captures.

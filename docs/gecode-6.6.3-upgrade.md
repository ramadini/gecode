# Dashed Solver: Gecode 6.6.3 upgrade

## Overview

Dashed Solver has been upgraded from Gecode 6.6.2
to Gecode 6.6.3, released on December 14, 2026.

The upgrade preserves the Dashed bounded-string implementation
and the Git history of both projects.

## Revisions

- Previous Dashed revision:
  227ea33d939ac6003ec758af3c1bad16e1d3be02
- Upstream release: release-6.6.3
- Upstream revision:
  1d63fd206a069037c1297d6e76bd4d49e066f000

## Integration

The upstream release introduces 29 commits and changes
64 files relative to Gecode 6.6.2.

Only one textual merge conflict required manual resolution,
in gecode/support/failpoint.hpp.

Both the Dashed-specific NSIntSetRange phase and the new
upstream ThreadLaunch phase were preserved.

Generated source freshness and changelog consistency
checks passed.

The historical MiniZinc compiler with native string support
was preserved.

## Functional validation

| Configuration | Passed | Failed |
|---|---:|---:|
| CMake Release upstream check | 540 | 0 |
| Autoconf upstream check | 540 | 0 |
| CMake public test harness (CTest) | 5 | 0 |
| Sanitizer regression suite (CTest) | 3 | 0 |
| Fault injection functional checks | 32 | 0 |
| New FlatZinc float output regression | 1 | 0 |

All six Dashed-specific fault tests and all five new
upstream search fault tests passed their functional checks.

Additional successful checks included:

- Native FlatZinc string satisfiability.
- Native FlatZinc string unsatisfiability.
- End-to-end MiniZinc execution with string variables.
- FlatZinc floating-point output round-trip validation.

## Sanitizer validation

The ordinary Dashed and upstream regression suites passed
with AddressSanitizer, UndefinedBehaviorSanitizer,
LeakSanitizer, and Audit enabled.

The complete fault-injection suite passed all 32 functional
checks.

The previously documented MiniModel Float memory leak
remains unchanged:

- Leaked memory: 2288 bytes.
- Leaked allocations: 37.
- Affected test: Fault::MiniModel::FloatHeapFailures.
- Allocation origin: Gecode::min(FloatVarArgs const&).

No additional leaks were reported in the complete run.

The Float implementation was intentionally left unchanged.
An independent reproduction on an unmodified upstream
build has not been performed.

No permanent fault-test exclusion was introduced.

## Performance validation

The comparison reused nine Norn benchmark instances:
five HammingDistance and four Levenshtein instances.

Both revisions were compiled in Release mode with
-O3 -DNDEBUG and shared libraries.

Dynamic linking was verified independently for each
revision to prevent cross-version library contamination.

The benchmark used identical FlatZinc input, one solver
thread, fixed CPU affinity, a fixed random seed,
recomputation distance 1, alternating execution order,
nine samples, and twenty executions per sample.

| Instance | 6.6.2 (ms) | 6.6.3 (ms) | Change |
|---|---:|---:|---:|
| HammingDistance-0 | 4.521 | 4.453 | -1.50% |
| HammingDistance-1024 | 5.551 | 5.485 | -1.19% |
| HammingDistance-153 | 4.730 | 4.590 | -2.96% |
| HammingDistance-500 | 4.841 | 4.701 | -2.89% |
| HammingDistance-811 | 5.117 | 4.925 | -3.76% |
| Levenshtein-14 | 4.868 | 4.729 | -2.86% |
| Levenshtein-32 | 4.802 | 4.667 | -2.82% |
| Levenshtein-37 | 4.917 | 4.726 | -3.88% |
| Levenshtein-84 | 4.857 | 4.747 | -2.28% |

| Aggregate metric | Result |
|---|---:|
| Baseline aggregate median time | 44.205 ms |
| Upgraded aggregate median time | 43.023 ms |
| Aggregate runtime change | -2.67% |
| Aggregate speedup | 1.027x |
| Measured executions | 3240 |
| Instances with lower median runtime | 9/9 |
| Output differences | 0 |
| Maximum relative MAD | 4.89% |

All correctness comparisons passed.

The aggregate performance result satisfies the 5%
acceptance threshold used for this upgrade.

These short workloads measure end-to-end execution,
including process startup and FlatZinc parsing.
They do not establish isolated propagator performance
or statistical significance for individual improvements.

## Compatibility and scope

The shared-library SOVERSION changed from 55 to 56.
Downstream applications should be rebuilt against the
updated libraries.

Local validation covered Linux configurations without
MPFR and Qt/Gist.

Other platforms and optional configurations remain
subject to CI validation.

The upgrade preserves the existing Dashed architecture
without intentionally introducing unrelated solver changes.

## CI validation and promotion decision

Linux and Windows CI validation completed successfully.

macOS ARM64 validation remained incomplete because GitHub
Actions repeatedly failed to allocate hosted macos-15 runners
due to infrastructure capacity constraints.

The affected jobs did not reach the compilation or testing
stages. No macOS compilation or test failure was observed,
but successful macOS validation cannot be claimed.

On December 23, 2026, the promotion to master was approved
despite this infrastructure limitation, based on the successful
local validation, Linux and Windows CI results, and comparative
performance benchmark.

The macOS CI configurations remain enabled for subsequent
validation. No CI checks or branch protection rules were
intentionally weakened to permit the promotion.

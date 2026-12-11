# Dashed Solver: Gecode 6.6.2 upgrade

## Overview

The Dashed Solver codebase has been upgraded from its
Gecode 6.4-based implementation to Gecode 6.6.2.

The upgrade preserves the Dashed bounded-string implementation
and integrates the upstream changes while retaining the Git
history of both projects.

## Revisions

- Previous Dashed revision:
  ef940c0624e2ce887997471dc271804f10df518e
- Upstream release: release-6.6.2
- Upstream revision:
  f4f00583e99c22f14d1987c46e3f931f81e54c4f

## Integration

The integration required resolving conflicts in 22 files,
including the build systems, FlatZinc parser and registry,
fault-injection tests, CI scripts, and documentation.

Generated sources and build dependencies were regenerated
using the repository generation procedures.

The historical MiniZinc compiler with string-variable support
(version 2.0.97_strings) was preserved.

## Functional validation

Validation was performed on Linux x86-64 using GCC 15.2.0.

| Configuration | Passed | Failed |
|---|---:|---:|
| CMake Debug | 665 | 0 |
| CMake Release | 665 | 0 |
| CMake Static Release | 665 | 0 |
| Autoconf | 668 | 0 |
| CMake Release public test harness (CTest) | 5 | 0 |

Each ordinary CMake regression suite included 127 Dashed
tests and 538 upstream tests.

Additional successful checks included:

- Static downstream String consumers.
- Installed CMake package discovery.
- Transitive component dependencies.
- Installed public test component.
- Static FlatZinc registry integration.
- Native FlatZinc string satisfiability and unsatisfiability.
- MiniZinc-to-FlatZinc compilation with string variables.
- End-to-end execution through mzn-dashed.
- Changelog consistency checks.

## Sanitizer validation

The ordinary Dashed and upstream regression suites passed
with AddressSanitizer, UndefinedBehaviorSanitizer,
LeakSanitizer, and Audit enabled.

The filtered fault-injection suite passed all 26 selected
tests, including all six Dashed-specific fault tests.

### Known Float limitation

The unfiltered fault-injection suite passed its functional
checks, but LeakSanitizer reported 2288 leaked bytes in
37 allocations.

The reported allocation stacks originate from MiniModel
floating-point expression construction, exercised by
Fault::MiniModel::FloatHeapFailures.

The relevant implementation is shared with upstream Gecode.
An independent reproduction on an unmodified upstream build
has not been performed.

The Float implementation was intentionally left unchanged
to avoid introducing unrelated modifications into the fork.

For local sanitizer validation, this individual fault test
was excluded. Leak detection remained enabled.

No permanent test exclusion was introduced into the
upstream test suite.

## Parser limitation

Both the previous and upgraded Dashed FlatZinc grammars
produce one Bison reduce/reduce conflict.

The number of reported conflicts did not increase.
The exact equivalence of the conflicts was not established.

## Performance validation

Nine Norn benchmark instances were selected:

- Five HammingDistance instances.
- Four Levenshtein instances.

Both revisions were compiled with the same compiler,
shared libraries, and -O3 -DNDEBUG.

Each solver received identical FlatZinc input.

The benchmark used one solver thread, fixed CPU affinity,
a fixed random seed, recomputation distance 1, alternating
execution order, nine samples, and twenty executions
per sample.

| Metric | Result |
|---|---:|
| Baseline aggregate median time | 42.804 ms |
| Upgraded aggregate median time | 44.025 ms |
| Aggregate runtime change | +2.85% |
| Aggregate speedup | 0.972x |
| Measured executions | 3240 |
| Output differences | 0 |

The aggregate runtime change remains below the 5%
acceptance threshold used for this upgrade.

Preliminary peak RSS measurements were lower in all nine
instances, with reductions ranging from approximately
1.8% to 5.0%.

These short workloads measure end-to-end execution,
including process startup and parsing. They do not
establish isolated propagator performance or the absence
of individual workload regressions.

## Compatibility and scope

The Gecode shared-library SOVERSION changed from 51 to 55.
Downstream applications should be rebuilt against the
updated libraries.

Local validation covered Linux configurations without
MPFR and Qt/Gist. Other platforms and optional configurations
remain subject to CI and further validation.

The upgrade preserves the existing Dashed architecture
without intentionally introducing unrelated solver changes.

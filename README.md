# jtest

A testing framework for Jo, with a Python runner.

[API documentation](https://jtest.jo-lang.org/).

| Package | Platform | Provides |
| --- | --- | --- |
| `jtest` | pure | Suite declarations, assertions, and assertion results |
| `jtest-python` | python | `jtest.Runner` on Python |

The core and runner share the `jtest` namespace, outside Jo's implicitly
imported `jo` namespace.

## Install

In your project's `jo.toml`:

```toml
jo = "0.15"

[module.tests]
kind = "app"
depth = 2
platform = "python"
enable-ffi = true
src = ["tests/"]
packages = [
  { name = "jtest-python", version = "0.3" },
]
```

`depth = 2` allows the runner's dependency on the shared core package. Both
packages are available in the public registry. jtest 0.2.1 and its Ruby runner
`jtest-ruby` remain available for Jo 0.14.

## Write tests

```jo
import jo.IO.stdout
import jo.IO.args
import jtest.*

def main(): Unit receives stdout, args =
  val root = Testing.define("my tests", () => suites())
  Runner.runWithArgs(root)

private def suites(): Unit =
  suite: "math", () =>
    test: "adds numbers", () =>
      checkEquals("one plus one", 1 + 1, 2)
```

```sh
jo run tests
jo run tests -- math
jo run tests -- "math/adds numbers"
```

Assertions accumulate failures and retain their source locations. Unexpected
exceptions fail the current test, and execution continues. `Runner.runWithArgs`
exits with status 1 if any selected test fails. Use `Runner.run` when
you want to handle its Boolean result yourself.

Filters are test-path prefixes. The root's name is not part of a path. A filter
that matches no tests succeeds and skips all suite fixtures.

## Fixtures and parallel execution

Set `thisSuite.beforeSuite = () => setup()` for a once-per-run fixture. Only
selected suites are prepared, outermost first. Fixture exceptions abort the run.

Set `thisSuite.parallel = true` on a nested suite whose direct children are
independent. Parallel child suites share a pool; serial child suites preserve
their ordering. A parallel suite inside a serial child can start another pool,
so the worker count is a per-pool limit, not a global concurrency limit.
The root is a declaration container; put parallel work in a nested suite.

Reports stay in declaration order. Terminal progress is redrawn in place; CI
logs receive periodic progress lines. `NO_COLOR` disables terminal colors.

`JTEST_WORKERS` sets the default worker count, otherwise the host's available
CPU count is used. `Runner.run(root, filter, lanes)` overrides it: negative
values use the default, and zero selects one worker.

## Development

Use Jo 0.15.0, Python 3.12+, and JDK 17+.

```sh
jo run test-python
python3 scripts/check-output.py
jo package core
jo package python
```

The conformance tests run on the Python runner. The intentional failing test
scenarios verify reporting and exception recovery; the overall command succeeds
only when all conformance checks pass. `src/runner/` is shared source compiled into
the runner package; `src/python/` supplies the host operations.

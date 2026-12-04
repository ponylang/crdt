# crdt

Conflict-free replicated data types for Pony.

<!-- contributor-only -->
## Contributing with an AI assistant

Load the `pony-skills` skill when you start work on this project (see [ponylang/llm-skills](https://github.com/ponylang/llm-skills) to install or update it). Use the Pony skills it identifies for your task.

Read [CONTRIBUTING.md](CONTRIBUTING.md).
<!-- /contributor-only -->

## Linting

Run `make lint` before considering any work done. Fix all issues it reports. `make lint` runs pony-lint, which checks for style and correctness problems in Pony source files. A clean lint run is part of "done" — don't open a PR or report completion with lint issues outstanding.

## Building and testing

```bash
make                     # build + run tests, build examples (test is the default)
make test                # same as make
make test-one t=TestName # run a single test by name
make examples            # examples only
make config=debug        # debug build
make clean               # clean build artifacts + corral cache
```

## Design

Every CRDT is delta-state: a mutator both applies the change and returns a convergent delta that can be merged into any replica. `Convergent` and `Causal` are traits rather than interfaces because they carry private methods (`_create_in`, `_converge_empty_in`). Hash-based types come in pairs — a convenience alias over `HashEq` (for example `GSet`) and a generic class parameterized by `HashFunction` (for example `GHashSet`).

## Conventions

- Test files are prefixed `_test_` or `_prop_` (property tests), use `_`-prefixed private class names, and are registered in `crdt/_test.pony`.

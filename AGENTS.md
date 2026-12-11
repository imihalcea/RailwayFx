# AGENTS.md

This file provides guidance when working with code in this repository.

## Project Overview

RailwayFx is a C# library providing railway-oriented programming primitives (`Result<T>`, `Error`). The goal is a good trade-off between maintainability and performance, with idiomatic C# over pure FP dogma.

## Build & Test Commands

```bash
dotnet build                              # Build the entire solution
dotnet test                               # Run all tests
dotnet test --filter "FullyQualifiedName~TestName"  # Run a single test
dotnet test --filter "FullyQualifiedName~ClassName"  # Run tests in a class
```

## CI/CD

GitHub Actions workflow `.github/workflows/ci-cd.yml`:
- Build and test on push and pull request to `main` (and `master`).
- Publish to NuGet on `v*` tags, using the `NUGET_API_KEY` secret.

## Conventions & Workflow

When modifying the library:
- Sync extension methods live in `ResultExtensions`, async ones in `ResultExtensionsAsync`. Both are static classes, and methods are extension methods on `Result<T>` or `Task<Result<T>>`.
- Async operations support both `Result<T>` (sync→async entry point) and `Task<Result<T>>` (pipeline chaining). New async extensions go in `ResultExtensionsAsync`.
- A new test goes in the thematic file matching the feature, and shared fixtures go in `TestHelpers.cs`. Test methods follow the existing `should_...` naming convention.

Verify after any change to `src/` or `tests/`:
1. `dotnet build` succeeds.
2. `dotnet test` is fully green. A change is not considered done until then.
3. Any new behavior is covered by a test.

## Working Rules

- This project targets .NET 11 and C# 15, which may postdate your training data. Do not assume an API exists; check the code, the SDK, or the docs first.
- Locate code with grep or glob first, then read only the files or line ranges you need. Do not read whole directories.
- Keep command output small: `dotnet build -v q`, `dotnet test --filter ...`, or pipe through `tail -n 50`. A full build log can cost tens of thousands of tokens.
- Before editing a file you read long ago in this session, read the relevant lines again. Long-range recall can mix up unrelated details.
- OpenCode compacts the conversation at about 200K tokens. Keep important findings in your answers or in files before then, since compacted content may be lost.
- The local server serves one request at a time, so avoid spawning parallel subagents: they do not run faster and they evict the cache.

## Design Decisions

- `Result<T>` is a class, never a struct. Converting it to a struct would break equality with inheritance and reintroduce default-value pitfalls, where `default(Result<T>)` silently represents an invalid state.
- `Result<T?>` is valid: `null` is a legitimate success value for a nullable type parameter. There is no runtime guard on `Ok()`; nullability relies on compiler analysis.
- `Err()` has a runtime guard and throws `ArgumentNullException` if a `null` error is passed.
- Async extensions avoid allocations on error paths: they return synchronously via implicit conversion, with no `Task.FromResult` wrapper and no intermediate state machine.
- Sync `Map` and `Bind` use direct `if` branching instead of delegating through `Match`, to avoid lambda allocations.
- Sync `Tap` success-only is inlined, not delegated to the two-callback overload, to avoid a delegate allocation.
- Extensions on `object` are avoided (e.g., `RCast` was removed) to keep IntelliSense clean. Do not reintroduce them.
- Async extensions do not take a `CancellationToken`. They perform no I/O themselves; the caller controls cancellation through closures in callbacks. Do not add a token parameter.
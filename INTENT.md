# Project intent

`cols` extracts numbered fields from line-oriented text for people composing shell pipelines. It provides a short, discoverable alternative to writing an awk expression for common field selections, with native performance competitive with `cut` and faster than awk on the common workloads measured by this project.

The Bash prototype in `prior_art/` established the original interface. A native executable also receives inherited `IFS` directly, supporting shell-style separator configuration that the prototype's interpreter could reset. The README retains the background and user-facing examples.

## Scope and constraints

- Select fields using positive or negative indices, closed and open ranges, and comma- or space-separated selectors; preserve order and repeated selections.
- Support default whitespace, literal, shell-IFS, PCRE2 regex and whole-line splitting, plus Unicode code-point selection. Character mode was added after the original MVP.
- Resolve separator configuration in the order flags, `COLS_IFS`, `IFS`, default. Later conflicting flags win. Output joining has an explicit override.
- Make absent promised fields visible with at most one null per range. Offer strict validation and explicit clamping; see [terminology](TERMINOLOGY.md) and the README for the current contract.
- Preserve one output record per input record by default. Explicit filtering, newline-containing output configuration, and fail-fast errors have documented exceptions.
- Accept standard input and ordered file inputs, including paths with spaces; support CRLF and growing input lines without a fixed length cap. Keep diagnostics on stderr and data on stdout. Offer JSON and NDJSON output.
- Keep the Zig core as pure in-memory computation behind a C FFI. The C CLI consumes that same interface and owns I/O and environment access. PCRE2-8 is statically linked; its dependency is pinned in `build.zig.zon`.
- Target macOS aarch64, Linux aarch64/x86_64, and Windows aarch64/x86_64. Preserve the MIT license and existing attribution.
- Retain English-default localization groundwork in the prepare phase; full translation work requires a separate scope decision.

## Non-goals and deferred work

This is not a table formatter or general text processor: computed fields, arithmetic and substitutions belong in other pipeline tools. JSON input, progress indication, additional distribution packaging and Windows path refinements remain parked in [PLAN.md](PLAN.md). The existing native tool does not authorize replacing a separately installed shell prototype. Tagged releases occur on request.

## Verification

`./test` is the complete existing correctness entry point, covering the Zig core and CLI acceptance cases; `./build` builds the optimized package. `./build_all` is the existing five-target build command. The 30 prototype cases establish historical behavior except where later decisions deliberately changed it, notably inherited IFS and missing-field handling. Current acceptance cases live in `tests/cli/cols_cli_test`, with unit tests alongside the Zig modules.

Performance comparisons and complexity checks use the project's benchmark entry point, `./bm`, under the shared performance-profiling policy. Measurements are evidence for particular workloads, not a guarantee for every input. Mechatron Prime CI is the project's continuous-integration service; its selected Nix checks are listed in `.mechatron-prime/targets`.

## Decision provenance

This document consolidates the original overview and the completed July 2026 kickoff and missing-field refinements. Their exact historical text remains recoverable at commit `fab7a7f`; [the completion log](docs/PLAN_LOG.md) records the later releases and superseded constraints. Current interface details belong in [README.md](README.md).

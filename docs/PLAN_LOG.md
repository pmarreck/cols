# Completed work

This is a public-facing summary of the former plan and completed inbox specifications. Exact original records remain in Git at `fab7a7f` under `PLAN.md`, `PROJECT_OVERVIEW.md` and `inbox/processed/`. Summaries omit personal setup and coordination details rather than copying them into new documents. Dates below are historical completion dates; old timing labels were not reinterpreted.

## July 6, 2026

- [x] Built the pure Zig core, C FFI and C CLI with pinned Zig 0.16 and PCRE2 dependencies, sandboxed Nix builds, ReleaseFast defaults and a suppressible debug banner.
- [x] Ported the 30 prototype acceptance cases and added splitter, precedence, JSON, UTF-8, CRLF and file-input coverage; recorded 59 unit and 92 CLI checks passing at the first milestone.
- [x] Built all five target combinations, published the repository and documented the interface and inherited-IFS behavior.
- [x] Measured literal-mode performance after early-exit splitting, single-byte scanning and ascending-selector stream emission: 0.220s versus cut's 0.237s CPU on the recorded workload; recorded whitespace mode at 3.65 times gawk's speed and linear scaling.
- [x] Added negative indices, Unicode code-point selection and `-F ''` character splitting; released tag `20260706.d43dee6` with five-platform binaries and checksums.

## July 7, 2026

- [x] Distinguished open ranges from promised closed ranges; introduced visible missing-field values, JSON nulls, strict validation, only-delimited filtering, line buffering and explicit clamping, with 94 unit and 150 CLI checks recorded at version 0.2.0.
- [x] Fixed stream/general-path disagreement for only-delimited filtering and surfaced PCRE2 match errors; completed the findings recorded in `CODE_REVIEW.md`.
- [x] Refined promised ranges to at most one null each, removed the superseded 2^24 extent refusal and preserved independent atom evaluation; strict validation identifies the first gap per range.
- [x] Added streaming NDJSON, preserving valid completed records after strict failure and last-option precedence between JSON and NDJSON.
- [x] Released version 0.3.0 as `20260707.e6e1a01`, superseding the earlier temporary hold on another tagged release; removed the stale awaiting-release entry.

## Later maintenance

- [x] Configured Mechatron Prime CI in `fab7a7f`, replacing the historical CI provider referenced by the original plan.

## Preserved specification details

The current interface is described in `../README.md` and `../TERMINOLOGY.md`. The original default clamping rule and the MVP exclusion of character selection were superseded by the completed feature work. The first null batch's one-null-per-missing-position rule and huge-range refusal were superseded by one null per promised range. `--null-value ''` suppresses an entire missing slot without a dangling separator; `--json --clamp` emits shorter arrays. Character mode remains exempt from field-null, strict and only-delimited semantics. Line-buffered mode must support live pipelines without waiting for a full input buffer.

The kickoff's localization scope was groundwork only, with English fallback and no translation campaign. Its dependency integration and architecture are retained in the build files and `../INTENT.md`. Historical instructions about version-control tooling, CI providers, local paths and notification recipients are superseded by current project guidance and are not active requirements.

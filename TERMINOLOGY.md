# Terminology

- **Spec / selector:** a 1-indexed field or code-point selector, such as `n`, `m-n`, `m-`, `-1` or `-3--1`. Specs combine with commas or separate arguments. Zero and statically reversed ranges are invalid.
- **Atom:** one single-position or range selection within a spec. Atoms are evaluated independently, so an absent selection cannot suppress a later present field.
- **Promised selection:** a single position or a same-sign closed range with a fixed extent. Missing positions produce at most one null per range. Negative anchors place the missing indication on the far-from-end side.
- **Elastic selection:** an open range or mixed-sign range whose extent depends on the line. It emits only available fields without null padding.
- **Clamping:** the explicit `--clamp` field mode, or the normal behavior of character selection, that shrinks selections to available positions. `--clamp` and `--strict` conflict; a custom null value is inert under clamping.
- **Null:** an absent promised field, displayed as `∅` by default or a configured UTF-8 string. An empty null string suppresses the missing slot, including its separator. JSON and NDJSON use JSON `null` independently of the display string.
- **Line correspondence:** one output record for each input record by default, including empty records. `--only-delimited` deliberately filters lines with fewer than two fields before strict validation; newline-containing output separators or null values change physical line counts. Strict and I/O failures stop further processing.
- **Separator modes:** default runs of whitespace, literal string, shell-IFS character set, PCRE2 regex, whole-line and code-point splitting. Empty separators select whole-line mode except `-F ''`, which splits by code point.
- **Joiner / OFS:** the string between selected output fields, normally derived from the separator mode and overridden by `-O` / `--output-sep`.
- **Character:** one Unicode code point in `-c` mode, with invalid UTF-8 bytes each occupying one position. It is not a grapheme cluster. Character mode clamps and is exempt from field-null, strict and only-delimited behavior.
- **Prior art:** `prior_art/bash_cols` and its 30-case Bash suite, preserved as the original behavioral baseline. Later accepted specifications supersede the prototype where documented.

# Changelog

## 1.0.0 - 2026-12-10

### Added
- `join(...parts)`: variadic clean join with boundary-slash collapsing.
- `stem(p)`, `dir_name(p)`, `base_name(p)`, `extension(p)`: name/component helpers.
- `is_hidden(p)`, `is_absolute(p)`: boolean path predicates.
- `normalize(p)`: lexical `.`/`..` resolution with slash collapsing.
- `split_path(p)`: component split (absolute paths lead with `"/"`).
- `tilde_expand(p)`: `~`/`~/` expansion via the `HOME` environment variable.
- `relative_path(from, to)`: Go-style lexical relative path (result map).
- `with_extension(p, ext)`: replace/strip the final component's extension.
- Fail-closed validation: every function returns
  `{ ok: false, error: "<fn>: <message>" }` on invalid input instead of
  aborting; helpers are fully inlined, callees ordered above callers.

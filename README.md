# mz_path

POSIX-style path manipulation utilities for Mozhi. Pure lexical operations on
path strings — no filesystem access and no I/O. Every public function
validates its arguments first and returns
`{ ok: false, error: "<fn>: <message>" }` for invalid input (a non-string or
empty path); on success it returns the plain value documented below.

## Install

```
mz i github:mozhi-cb/mz-path@v1.0.0
```

## Quick start

```mozhi
import mz_path

echo(mz_path.join("docs", "notes", "todo.txt"))        # docs/notes/todo.txt
echo(mz_path.base_name("/home/mira/notes/todo.txt"))   # todo.txt
echo(mz_path.dir_name("/home/mira/notes/todo.txt"))    # /home/mira/notes
echo(mz_path.stem("report.final.pdf"))                 # report.final
echo(mz_path.extension("report.final.pdf"))            # pdf
echo(mz_path.normalize("docs/./img/../notes"))         # docs/notes
echo(mz_path.relative_path("/a/b/c", "/a/x/y").value)  # ../../x/y
```

## API

### join(...parts) -> string
Variadic clean join. Empty parts are skipped and exactly one `/` separates
consecutive parts (boundary slashes are collapsed; a leading `/` on the first
part makes the result absolute). Returns `{ ok: false, error: ... }` when any
part is not a string.
- `mz_path.join("a/", "/b")` -> `"a/b"`

### stem(p) -> string
File name of `p` without its final extension (everything after the last dot
of the final component, unless the name starts with a dot). Errors on an
empty or non-string path.
- `mz_path.stem("archive.tar.gz")` -> `"archive.tar"`

### dir_name(p) -> string
Directory part of `p`: everything before the final `/`. Bare file names give
`"."`, the parent of `/x` is `"/"`. Trailing slashes are ignored.
- `mz_path.dir_name("/a/b/c.txt")` -> `"/a/b"`

### base_name(p) -> string
Final component of `p`. Trailing slashes are stripped first; `/` maps to
`"/"`.
- `mz_path.base_name("/a/b/c.txt")` -> `"c.txt"`

### extension(p) -> string
Extension of the final component (text after the last dot, excluding a
leading dot of a hidden file). `""` when there is no extension.
- `mz_path.extension("archive.tar.gz")` -> `"gz"`

### is_hidden(p) -> boolean
True when the final component of `p` starts with a dot.
- `mz_path.is_hidden("/repo/.env")` -> `true`

### normalize(p) -> string
Lexical cleanup: collapses duplicate slashes, removes `.` segments and
applies `..` segments (a root `/` absorbs `..`; a relative path keeps leading
`..`). Removes the trailing slash. Empty result becomes `"."`.
- `mz_path.normalize("//a/./b/../c/")` -> `"/a/c"`

### split_path(p) -> array
Splits `p` into components. Absolute paths start with the `"/"` element;
empty segments from duplicate or trailing slashes are dropped; `.` and `..`
are preserved as-is.
- `mz_path.split_path("/a/b")` -> `["/", "a", "b"]`

### is_absolute(p) -> boolean
True when `p` starts with `/`.
- `mz_path.is_absolute("/tmp")` -> `true`

### tilde_expand(p) -> string
Expands a leading `~` or `~/` using the `HOME` environment variable. Other
paths pass through unchanged; `~user` forms and an unset `HOME` return an
error result.
- `mz_path.tilde_expand("~/notes")` -> `"/home/mira/notes"` (when HOME is `/home/mira`)

### relative_path(from, to) -> result
Lexical relative path from `from` to `to` (Go-style: both treated as
directories, result never starts with `/`). Returns
`{ ok: true, value: <path> }`, `{ ok: true, value: "." }` for equal paths, or
`{ ok: false, error: ... }` for empty/non-string input and for mixing an
absolute with a relative argument.
- `mz_path.relative_path("/a/b", "/a/b/c/d").value` -> `"c/d"`

### with_extension(p, ext) -> string
Replaces the extension of the final component with `ext` (a leading dot is
added when missing; `""` removes the extension). Errors when `ext` is a bare
dot or contains a slash.
- `mz_path.with_extension("archive.tar.gz", "zip")` -> `"archive.tar.zip"`

## Testing

```
mz test
```

The test suite is deterministic and uses no filesystem access (mz_path is
pure string logic).

## License

MIT — Copyright (c) 2026 mozhi-cb. See LICENSE.

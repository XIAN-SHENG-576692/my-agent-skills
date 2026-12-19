---
name: c99-library-generator
description: Design and implement Jinja2 generators for C99 libraries. Use for type-specific C99 code generation, compile-time overrides, or concrete and prefix-only releases.
---

# C library

- Objective — Design and implement a Jinja2 generator for a C99 library.

## Layout

- `docs/` — library documentation
- `generated/` — library output (git-ignored)
- `setup/` — environment scripts
- `templates/{include,src,tests}/` — Jinja2 templates for headers, sources and tests
- `tools/` — library utilities

## C99 library

- Use pure functions. Prioritize performance over readability.
- Use include guards. Limit standard headers to `<stdint.h>`, `<stddef.h>`, `<stdbool.h>` and, only when needed, `<string.h>`.
- Pack and unpack fields byte by byte with explicit endianness.
- Caller handles byte transmission and reception, fragmentation, timing and error recovery.
- Use `UPPER_SNAKE_CASE` for macros, constants and enum members. Use `lower_snake_case` for everything else.

### Prohibited

- Dynamic allocation, mutable global or static state, internal state machines, side effects
- Hardware access, driver calls, I/O, timeouts, retries, polling, non-blocking logic, buffering, stream parsing
- Callbacks, function pointers, `inline` functions, `_Generic`, `struct`, magic numbers

### Compile-time overrides

- Make every function independently replaceable. Never declare functions `static`.
- Let users define `<FILE_NAME>_MY_FUNC_HEAD_INC` and `<FILE_NAME>_MY_FUNC_TAIL_INC` to include their own header.
- Guard each default implementation with `#ifndef <FUNCTION_NAME>`.

## Generation

- Generate every .c/.h file from Jinja2 templates.
- Prefix all externally visible C elements and generated .c/.h filenames. Omit the prefix separator when the prefix is empty.
- Generate type-specific implementations using Jinja2 loops and macros. Suffix every function name with its type. Cover all primitive widths (`_u8`, `_i8`, `_u16`, `_i16`, `_u32`, `_i32`, `_u64`, `_i64`, `_f32`, `_f64`) or use custom type names.

## Environments and releases

- CLI only. Bootstrap development, test, debug and CI/CD environments via `setup/init-<purpose>-<host>.sh` scripts (e.g., `setup/init-dev-ubuntu.sh`).
- Use GitHub Actions to build, test and publish both release formats.
	- Concrete source — fully rendered with the configured prefix.
	- Prefix-only template — expand all generation steps except prefix substitution.
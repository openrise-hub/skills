# Strict AI-Guardrail Linting Rules (C / C++ / Clang-Tidy + Sanitizers)

Apply strict compiler warnings, static analysis, and runtime sanitizers across all C and C++ targets so memory bugs, undefined behavior, buffer overflows, and monolithic functions are caught at compile and test time.

## Compiler Warning Flags (`CMakeLists.txt`)

```cmake
if(MSVC)
  add_compile_options(/W4 /WX /permissive- /sdl)
else()
  add_compile_options(
    -Wall -Wextra -Wpedantic -Werror
    -Wshadow -Wconversion -Wsign-conversion
    -Wnull-dereference -Wformat=2
    -Wstrict-prototypes
  )
endif()
```

## Core `.clang-tidy` Rule Set

```yaml
Checks: >
  -*,
  bugprone-*,
  cert-*,
  clang-analyzer-*,
  misc-unused-*,
  modernize-*,
  performance-*,
  readability-function-cognitive-complexity,
  readability-function-size,
  readability-braces-around-statements,
  readability-else-after-return,
  -modernize-use-trailing-return-type
WarningsAsErrors: '*'
CheckOptions:
  - key: readability-function-cognitive-complexity.Threshold
    value: '15'
  - key: readability-function-size.LineThreshold
    value: '90'
  - key: readability-function-size.ParameterThreshold
    value: '5'
```

## Best Practices & Safety Invariants

- **Bounded memory & strings (C):** Never use `gets`, `strcpy`, `strcat`, `sprintf`, or unbounded `scanf("%s")`. Always use `snprintf`, explicit buffer lengths, checked allocations, and ring buffers / capacity caps on unbounded streams.
- **Modern C++ ownership:** Prefer RAII (`std::unique_ptr`, `std::vector`, `std::span`, `std::string_view`), `std::variant` + `std::visit` for discriminated unions, and `std::expected` / `std::optional` for fallible operations. Zero raw owning `new`/`delete`.
- **Sanitizers in CI/debug builds:** Enable `-fsanitize=address,undefined` (ASan + UBSan) in test builds to catch out-of-bounds reads, use-after-free, leaks, and signed overflow immediately.

## Verification Commands

```bash
cmake -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
cmake --build build
ctest --test-dir build --output-on-failure
```

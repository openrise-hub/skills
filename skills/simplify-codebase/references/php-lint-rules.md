# Strict AI-Guardrail Linting Rules (PHP / PHPStan + Pint)

Apply strict static analysis and modern PHP 8.2+ typing across all application code (`app/`, `src/`) so future edits and coding agents cannot introduce untyped arrays, silent nulls, `@` error suppression, or monolithic controllers.

## Core Rule Set

1. Require `declare(strict_types=1);` at the top of every PHP file.
2. Configure **PHPStan** at level 9 (or `max`) in `phpstan.neon`:

```neon
parameters:
  level: 9
  paths:
    - app
    - src
  checkMissingCallableSignature: true
  checkUninitializedProperties: true
  treatPhpDocTypesAsCertain: false
  reportUnmatchedIgnoredErrors: true
```

3. Enforce formatting and modern idioms with **Laravel Pint** or **PHP-CS-Fixer** (`declare_strict_types`, `strict_comparison`, `no_unused_imports`, `ordered_imports`, `void_return`, `final_class` where appropriate).

## Best Practices & Idioms

- **Make illegal states unrepresentable:** Use PHP 8.1+ backed `enum` types, `readonly` DTO classes, and exhaustive `match` expressions instead of magic strings, associative array bags, and nested `if/else` chains.
- **Trust boundaries:** Validate all HTTP/CLI inputs once at the boundary (FormRequests / typed DTOs), use parameterized queries exclusively (never concatenate SQL), and escape rendered HTML/Blade output.
- **Error handling:** Never use `@` error suppression or empty `catch (\Throwable $e) {}` blocks; preserve `$previous` when wrapping exceptions.
- **Complexity discipline:** Keep controllers thin (delegate domain logic to focused actions/services), limit function length (`<= 60-90` lines) and nesting (`<= 3` levels).

## Verification Commands

```bash
vendor/bin/phpstan analyse
vendor/bin/pint --test
vendor/bin/phpunit
```

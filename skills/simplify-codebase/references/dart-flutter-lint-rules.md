# Strict AI-Guardrail Linting Rules (Dart / Flutter)

Apply strict analyzer settings in `analysis_options.yaml` across `lib/` and `test/` so future edits and coding agents cannot introduce implicit `dynamic`, unawaited futures, undisposed controllers, or bloated widgets.

## Core Rule Set (`analysis_options.yaml`)

```yaml
include: package:flutter_lints/flutter.yaml

analyzer:
  language:
    strict-casts: true
    strict-inference: true
    strict-raw-types: true
  errors:
    missing_required_param: error
    missing_return: error
    invalid_assignment: error
    dead_code: error
    unused_import: error
    unused_local_variable: error
    unawaited_futures: error
    avoid_dynamic_calls: error
    cancel_subscriptions: error
    close_sinks: error

linter:
  rules:
    - always_declare_return_types
    - avoid_dynamic_calls
    - avoid_empty_else
    - avoid_print
    - cancel_subscriptions
    - close_sinks
    - directives_ordering
    - exhaustive_cases
    - prefer_const_constructors
    - prefer_const_declarations
    - prefer_final_fields
    - prefer_final_locals
    - require_trailing_commas
    - unawaited_futures
    - unnecessary_await_in_return
    - use_build_context_synchronously
    - use_super_parameters
```

## Best Practices & Idioms

- **Make illegal states unrepresentable:** Use Dart 3 `sealed class` hierarchies with exhaustive `switch` expressions for screen/async state (`Loading`, `Loaded`, `Error`) instead of nullable fields and boolean flags.
- **Widget decomposition:** Keep `build()` methods small and declarative; extract reusable `StatelessWidget` classes rather than deep helper methods returning `Widget`.
- **Resource hygiene:** Always dispose `TextEditingController`, `AnimationController`, `StreamSubscription`, and audio/file handles in `dispose()`, and check `if (!mounted) return;` before using `BuildContext` across async gaps.

## Verification Commands

```bash
dart format --output=none --set-exit-if-changed .
flutter analyze --fatal-infos
flutter test
```

---
name: simplify-codebase
description: >-
  Ruthlessly simplifies, hardens, and strictly types a codebase while preserving
  external behavior. Use when the user asks to review or simplify a codebase,
  cut LOC and branches, question abstractions, enforce discriminated unions,
  run a trust-boundary or error-handling audit, trim dependencies, overhaul test
  signal-to-noise, or add strict AI-guardrail linting rules.
---

# Simplify Codebase

A behavior-preserving, 7-pass codebase overhaul that cuts branches and executable LOC, eliminates impossible states, removes duplication and bloat, hardens boundaries, and locks in strict automated linting so complexity cannot creep back.

Run all 7 passes for a full repository overhaul, or run only the specific pass the user requests.

## Non-Negotiable Constraints

1. **Preserve external behavior:** Treat public APIs, CLI flags, HTTP contracts, rendered output, and UI flows as invariants unless the user explicitly approves breaking changes.
2. **Measure before touching code:** Record baseline file count, executable LOC (separating static assets/data tables from logic), branch count (`if`, `switch`, `case`), and max function complexity before making edits.
3. **Verify after every pass:** Run typecheck, tests, and builds incrementally. Never weaken or delete a test just to make a refactor pass.
4. **Zero silent workarounds:** Never add `eslint-disable`, `@ts-ignore`, `@ts-expect-error`, `any`, or `!` non-null assertions to dodge a rule. Fix the underlying design.

## The 7 Passes

### Pass 1: Baseline & Abstraction Interrogation
- Measure current LOC and branch counts per module so before/after deltas are exact.
- Question every big-picture abstraction: wrappers that only forward arguments, parallel legacy APIs, single-implementation interfaces, premature factories, and monolithic files (e.g. giant UI components or god handlers).
- Target a 2-4x reduction in executable branches and boilerplate within hotspot modules. Delete dead files, dead exports, and orphaned helpers first.

### Pass 2: Single-Source-of-Truth & Duplication Purge
- Find every concept defined in more than one place: config validation, enum sets, GraphQL/SQL queries, badge/feature metadata tables, serialization/rendering pipelines, and route auth boilerplate.
- Consolidate each into one canonical, zero-dependency (and browser-safe where shared) module so changing a rule requires editing one file instead of three.

### Pass 3: Make Illegal States Unrepresentable
- Audit every `useState` cluster, optional field (`?:`), and boolean flag across domain models, API responses, and UI state.
- Replace impossible combinations (such as `isLoading && error`, `unlocked: false` with a non-null `tier`, or `connected: true` with optional `login`) with strict discriminated unions and exhaustive `switch` statements.
- Collapse scattered component state into a single coherent config object or reducer where appropriate.

### Pass 4: Trust-Boundary & Security Audit
- Trace every untrusted input entering the system: URL params, cookies, webhooks, HTTP bodies, env vars, CLI flags, file paths, and rendered SVG/HTML/SQL strings.
- Validate, normalize, and escape each input once at the system boundary via a shared parser, and remove redundant defensive checks deeper inside pure logic.
- Verify path-traversal guards, constant-time signature checks, allowlists for dynamic styles/colors, and safe secret handling (never persisting tokens to `localStorage` or logs). Add regression tests for every boundary hazard found.

### Pass 5: Error-Handling & Failure-Mode Audit
- Inspect every `try/catch`, `.catch()`, network call, and fallback path.
- Eliminate silent error swallows, generic catch-all messages that hide root causes, missing HTTP status checks, and `return promise` inside `try/catch` (require `return await`).
- Express expected failure modes with typed discriminated Result unions (`{ ok: true; ... } | { ok: false; ... }`) and preserve `{ cause }` when rethrowing boundary errors.

### Pass 6: Dependency & Bundle Diet
- Audit `package.json`, lockfiles, and bundle outputs.
- Replace heavy or single-purpose dependencies with native Node/Web APIs (`node:util` `parseArgs`, `fetch`, `node:crypto`, `URLSearchParams`, `Intl`) or concise local helpers when practical.
- Remove unused dependencies and sync the lockfile (`npm install --package-lock-only` or package-manager equivalent) so CI lockfile installs stay green.

### Pass 7: Test Signal-to-Noise & Strict AI Linting Guardrails
- Review the test suite: rewrite brittle tests tied to removed private internals into behavior tests covering real edge cases, boundaries, and regressions; preserve full behavioral coverage.
- Upgrade linter and compiler settings to enforce simplicity permanently across all source directories (backend, API routes, CLI, and frontend). Consult the matching language reference for the exact strict rule set and project-specific overrides:
  - TypeScript / JavaScript: [typescript-lint-rules.md](./references/typescript-lint-rules.md)
  - Python: [python-lint-rules.md](./references/python-lint-rules.md)
  - Rust: [rust-lint-rules.md](./references/rust-lint-rules.md)
  - PHP: [php-lint-rules.md](./references/php-lint-rules.md)
  - C / C++: [c-cpp-lint-rules.md](./references/c-cpp-lint-rules.md)
  - Dart / Flutter: [dart-flutter-lint-rules.md](./references/dart-flutter-lint-rules.md)
  - PowerShell: [powershell-lint-rules.md](./references/powershell-lint-rules.md)
- Fix every lint and type error until `typecheck`, `lint`, `test`, and all production builds exit 0 cleanly.
- If the project includes a UI, render and visually inspect the built app in a real browser (desktop and mobile) to confirm zero visual regressions.

## Final Output Format

Always conclude with a concise before/after summary table:
- Area-by-area **Before vs After** LOC and branch counts (separating executable logic from static data/assets if applicable).
- Max cyclomatic complexity before vs after.
- Summary of deleted abstractions/dependencies, new discriminated unions, and active linter guardrails.
- Verification status (`typecheck`, `lint`, `test`, builds, and browser QA if applicable).

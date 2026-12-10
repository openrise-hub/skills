# OpenRise Skills

Agent skills built by [OpenRise](https://github.com/openrise-hub) for AI coding assistants (Antigravity, Claude Code, Cursor, Codex, and any agent supporting the Skills standard).

## Install

Install all skills in this repository:

```bash
npx skills add openrise-hub/skills
```

Install a specific skill:

```bash
npx skills add openrise-hub/skills --skill simplify-codebase
```

## Available Skills

### `simplify-codebase`

A behavior-preserving, 7-pass codebase overhaul that cuts executable LOC and branching, eliminates impossible states, removes duplication and bloat, hardens trust boundaries and error handling, trims dependencies, improves test signal-to-noise, and locks in strict automated linting rules so complexity cannot creep back.

- Skill definition: [`skills/simplify-codebase/SKILL.md`](./skills/simplify-codebase/SKILL.md)
- Language-specific strict guardrails:
  - TypeScript / JavaScript: [`typescript-lint-rules.md`](./skills/simplify-codebase/references/typescript-lint-rules.md)
  - Python: [`python-lint-rules.md`](./skills/simplify-codebase/references/python-lint-rules.md)
  - Rust: [`rust-lint-rules.md`](./skills/simplify-codebase/references/rust-lint-rules.md)
  - PHP: [`php-lint-rules.md`](./skills/simplify-codebase/references/php-lint-rules.md)
  - C / C++: [`c-cpp-lint-rules.md`](./skills/simplify-codebase/references/c-cpp-lint-rules.md)
  - Dart / Flutter: [`dart-flutter-lint-rules.md`](./skills/simplify-codebase/references/dart-flutter-lint-rules.md)
  - PowerShell: [`powershell-lint-rules.md`](./skills/simplify-codebase/references/powershell-lint-rules.md)

## License

Licensed under the GNU General Public License v3.0. See [LICENSE](./LICENSE).

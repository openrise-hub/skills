# Strict AI-Guardrail Linting Rules (TypeScript / ESLint Flat Config)

Apply these rules across all executable code (`src/`, `api/`, `web/src/`, etc.) so future edits and coding agents cannot reintroduce complexity, `any`, double-casts, unsafe assertions, bloated monoliths, or unhandled union branches.

## Core Rule Set (`eslint.config.js`)

Use `js.configs.recommended` + `tseslint.configs.strictTypeChecked` + `tseslint.configs.stylisticTypeChecked` with explicit TypeScript project resolution per `tsconfig.json`, plus:

```js
const AI_GUARDRAIL_RULES = {
  '@typescript-eslint/no-explicit-any': 'error',
  '@typescript-eslint/no-non-null-assertion': 'error',
  '@typescript-eslint/switch-exhaustiveness-check': 'error',
  '@typescript-eslint/consistent-type-imports': [
    'error',
    { prefer: 'type-imports', fixStyle: 'inline-type-imports' },
  ],
  '@typescript-eslint/consistent-type-assertions': [
    'error',
    { assertionStyle: 'as', objectLiteralTypeAssertions: 'never' },
  ],
  '@typescript-eslint/no-unused-vars': [
    'error',
    { argsIgnorePattern: '^_', varsIgnorePattern: '^_' },
  ],
  '@typescript-eslint/restrict-template-expressions': [
    'error',
    { allowNumber: true, allowBoolean: true },
  ],
  '@typescript-eslint/no-confusing-void-expression': [
    'error',
    { ignoreArrowShorthand: true },
  ],
  '@typescript-eslint/no-shadow': 'error',
  complexity: ['error', 10],
  'max-depth': ['error', 3],
  'max-params': ['error', 5],
  'max-lines-per-function': ['error', { max: 90, skipBlankLines: true, skipComments: true }],
  'max-lines': ['error', { max: 350, skipBlankLines: true, skipComments: true }],
  eqeqeq: ['error', 'always'],
  'no-else-return': 'error',
  'no-nested-ternary': 'error',
  'no-console': 'error',
  'no-param-reassign': 'error',
  'no-implicit-coercion': 'error',
  'prefer-const': 'error',
  'object-shorthand': 'error',
  'no-restricted-syntax': [
    'error',
    {
      selector: 'TSAsExpression > TSAsExpression',
      message: 'Avoid double type assertions (as unknown as T). Validate or narrow the value instead.',
    },
  ],
};
```

## Area-Specific Guardrails

- **Library / core `src/`:** Enable `'@typescript-eslint/explicit-module-boundary-types': 'error'` so exported function contracts cannot silently widen.
- **Server / API routes `api/`:** Allow structured server logging via `'no-console': ['error', { allow: ['info', 'warn', 'error'] }]` while banning `console.log`.
- **React apps (`web/src/**/*.{ts,tsx}`):** Install `eslint-plugin-react-hooks` and enable `'react-hooks/rules-of-hooks': 'error'` and `'react-hooks/exhaustive-deps': 'error'`.

## Recommended TypeScript Compiler Flags (`tsconfig.json`)

- `"strict": true`
- `"noUncheckedIndexedAccess": true`
- `"exactOptionalPropertyTypes": true`
- `"verbatimModuleSyntax": true`

## Scoped Overrides (Keep Narrow)

- **Test files (`**/__tests__/**`, `**/*.test.ts`):** May relax `complexity`, `max-depth`, `max-lines`, `max-lines-per-function`, `no-restricted-syntax`, `@typescript-eslint/no-non-null-assertion`, and `@typescript-eslint/unbound-method` (for spies) while keeping strict type safety.
- **Pure declarative data/artwork modules (e.g. SVG icon registries, lookup tables):** Relax only `max-lines`, `max-lines-per-function`, and `max-params` rather than disabling linting on the file.

## Fixing Common Strict Violations Without Disables

- **`complexity > 10` / `max-lines-per-function > 90`:** Extract cohesive pure helpers or subcomponents, or replace long `if/else` chains with lookup tables (`Record<Key, Value>`) or `switch` blocks.
- **`no-non-null-assertion`:** Replace `map[id] ?? map.default!` with a safe own-property `lookupOrFallback()` helper or explicit `DEFAULT_*` constant; check `document.getElementById('root')` explicitly.
- **`no-nested-ternary`:** Replace with an exhaustive `switch` helper or `Record<UnionKey, string>` map.
- **`return-await`:** Always `return await` promises inside `try/catch` blocks so rejections are caught locally.
- **`preserve-caught-error`:** Pass `{ cause: error }` when wrapping caught errors, or let clean domain errors propagate directly.
- **`consistent-type-assertions` & double-cast ban:** Use `const x: TargetType = { ... }` or runtime narrowing/type guards instead of `as unknown as T`.
- **`react-hooks/exhaustive-deps`:** Pass stable `Dispatch` setters directly into custom effect hooks instead of recreating wrapper object literals on every render.

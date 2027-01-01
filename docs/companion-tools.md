# Companion tools

Start with your language lint rules, then add CodeAnchor for repository policies such as issue-linked TODOs, removal conditions for workarounds, and environment variables declared in an example file. Run the [CodeAnchor CLI](https://github.com/farisabujolban/codeanchor) separately for checks that compare repository files or use Git history.

## Rules with a more specialized alternative

CodeAnchor includes these rules so you can get basic coverage without installing another plugin. If you need deeper checks, use the rule listed here. Once it runs in your project, you can set the matching `codeanchor/<rule>` to `'off'` in your ESLint config, so you don't get the same finding twice.

| CodeAnchor rule                    | Alternative and setup                                                                                                                                                                                                                                                                                                      |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `comment-expiry-date`              | [Unicorn: `expiring-todo-comments`](https://github.com/sindresorhus/eslint-plugin-unicorn/blob/main/docs/rules/expiring-todo-comments.md). Convert dated comments to the bracketed form, such as `TODO [2027-01-15]: ...`. Enable `checkDates` and `checkDatesOnPullRequests`, and include your team's markers in `terms`. |
| `no-array-sort-without-comparator` | [typescript-eslint: `require-array-sort-compare`](https://typescript-eslint.io/rules/require-array-sort-compare/). Enable typed linting and set `ignoreStringArrays: false` to require comparators on string arrays too. The rule checks arrays and typed arrays; it does not flag unrelated methods named `sort`.         |
| `no-double-type-assertion`         | [typescript-eslint: `no-unsafe-type-assertion`](https://typescript-eslint.io/rules/no-unsafe-type-assertion/). Enable typed linting to check narrowing assertions, including unsafe casts through `unknown`.                                                                                                               |
| `no-object-spread-accumulator`     | [Oxlint: `oxc/no-accumulating-spread`](https://oxc.rs/docs/guide/usage/linter/rules/oxc/no-accumulating-spread). Enable this rule explicitly. It checks reducers and loops.                                                                                                                                                |
| `no-process-exit`                  | [eslint-plugin-n: `no-process-exit`](https://github.com/eslint-community/eslint-plugin-n/blob/master/docs/rules/no-process-exit.md). Enable `n/no-process-exit` and use file overrides for CLI entry points that deliberately terminate the process.                                                                       |
| `no-promise-constructor-wrap`      | [eslint-plugin-promise: `avoid-new`](https://github.com/eslint-community/eslint-plugin-promise/blob/main/docs/rules/avoid-new.md). Enable `promise/avoid-new` explicitly. It is stricter: it flags all `new Promise()` calls, so allow intentional constructors where necessary.                                           |
| `require-error-cause`              | [ESLint: `preserve-caught-error`](https://eslint.org/docs/latest/rules/preserve-caught-error). Enable it explicitly on an ESLint version that provides it. Use `errorClassNames` for project-specific error types.                                                                                                         |

## Optional companion checks

- Use [typescript-eslint's type-checked presets](https://typescript-eslint.io/getting-started/typed-linting/) for checks such as unhandled promises and unsafe use of `any`.
- Use [Gitleaks](https://github.com/gitleaks/gitleaks) to scan staged changes and Git history for leaked secrets. The CodeAnchor credential rules look for patterns in the files ESLint processes.
- Use [eslint-plugin-regexp](https://github.com/ota-meshi/eslint-plugin-regexp) for regex correctness and performance, and [eslint-plugin-jsx-a11y](https://github.com/jsx-eslint/eslint-plugin-jsx-a11y) for accessibility checks on JSX.

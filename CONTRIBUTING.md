# Contributing to `@drylikov/once-event-promise`

Thanks for your interest in contributing!

## Getting Started

Make sure you have [Node.js](https://nodejs.org/) and [pnpm](https://pnpm.io/) installed, then clone the repository and install dependencies:

```bash
git clone [https://github.com/drylikov/once-event-promise.git](https://github.com/drylikov/once-event-promise.git)
cd once-event-promise
pnpm install
```

## Development Scripts

- `pnpm build` — compile TypeScript into `dist/`
- `pnpm typecheck` — type-check tests with `test/tsconfig.json`
- `pnpm test` — run the Jest test suite

## Submitting Changes

1. Create a new branch from `main` (e.g., `git checkout -b fix/my-change`).
2. Make your changes and follow the conventions in `.editorconfig`.
3. Run all checks before opening a pull request:

   ```bash
   pnpm build && pnpm typecheck && pnpm test
   ```

4. Open a Pull Request against `main` with a clear description of your change.

## Reporting Issues

Please open a [GitHub Issue](https://github.com/drylikov/once-event-promise/issues) with a minimal reproduction example when reporting a bug.

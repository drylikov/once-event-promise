# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- GitHub Actions CI workflow (`.github/workflows/ci.yml`) running build, typecheck, and tests.
- `LICENSE` (MIT), `.gitignore`, and `CONTRIBUTING.md`.
- `typecheck` script (`tsc --noEmit -p test/tsconfig.json`).
- `exports`, `homepage`, and `keywords` fields in `package.json`.
- Status badges and `Contributing` section in `README.md`.

### Fixed
- Resolve with `[err]` instead of rejecting when calling `once(emitter, 'error')`.
- Use `import type` with `.js` extension in `src/types.ts` for ESM compatibility.
- Enable TypeScript diagnostics in Jest (`ts-jest`) configuration.
- Fix `author` and `repository.url` (`git+https://`) fields in `package.json`.
- Remove nonexistent `./@types` entry from `tsconfig.json`.
- Update `.changeset/config.json` `baseBranch` to `main`.
- Fix package import name and code examples in `README.md`.

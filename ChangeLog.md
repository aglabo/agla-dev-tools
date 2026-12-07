---
title: "agla-dev-tools Change Log"
version: "0.1.2"
date: 2026-12-07
tags:
  - release
summary: >
  v0.1.2 adds a betterleaks runner and cross-env wrappers, unifies runner config resolution,
  consolidates the Node.js bin wrappers, and refreshes documentation and tool configs.
---

## [0.1.2] - 2026-12-07

### Features

- Add a `betterleaks` runner (`runners/run-betterleaks.sh`). Use it in the `lefthook` pre-commit hook and `scan:secrets`.
- Add `cross-env` wrapper scripts for POSIX and Windows. Run the shell lint and format scripts with `MSYS=NOGLOB`.
- Unify config resolution in the runners.
  - Local `configs/` take priority over global configs.
  - `XDG_CONFIG_HOME` and `HOME` are supported.
- Exit with code 78 (`EXIT_CONFIG_NOT_FOUND`) and a clear message when a runner cannot find its config.
- Support multiple spec files and glob patterns in `shellspec-exec.sh`.
- Make `shfmt` follow `.editorconfig`, and exclude spec files and generated directories from `shellcheck`.
- Switch the default AI model of the commit message hook from `gpt-6-luna` to `opus`.
  - Add `fable` and Copilot models to the supported list.

### Refactor

- Consolidate the Node.js wrappers in `bin/` into shared runners.
  - Runners: `bin/libs/run-node-bin` and `run-node-bin.cmd`.
  - Covered wrappers: `commitlint`, `concurrently`, `cross-env`.
  - Also covered: `ls-lint`, `rimraf`, `secretlint`.
- Remove the obsolete `resolve-paths.lib.sh` and its tests.
- Normalize headers, conditionals, and formatting in the runner libraries.

### Documentation

- Rewrite `README.md` and `README.ja.md` as package documentation. Add a commands table and an updated tools list.
- Update `CONTRIBUTING.md` and `CONTRIBUTING.ja.md`.
  - Replace the repository placeholders.
  - Add setup steps, requirements, and test and lint commands.
- Restructure the `commit-message-generator` agent definition.

### Configuration

- Update `.editorconfig`, `.gitignore`, `.shellspec` and `cspell` configs.
- Update `textlint`, `commitlint` and `cliff` configs.
- Unify header paths and use `https` copyright URLs.
- Remove the local `betterleaks` and `secretlint` configs.
- Add `.github/workflows/actions.lock` and update the CI workflows.

## [0.1.1] - 2026-10-27

### Features

- Add POSIX and Windows wrapper scripts for `rimraf`.
- Add `rimraf` as a dependency.
- Update the package manager, Node.js requirement, and development dependencies.
- Recognize `fable` as an Anthropic model in the commit message hook.

### Configuration

- Update CI workflow names, concurrency settings, and reusable workflow references.
- Anchor `.gitignore` exceptions at the repository root and ignore `temp` and `tmp` at any depth.
- Upgrade the Markdown plugin and development dependencies; add pnpm workspace configuration.
- Add an empty MCP server configuration and assign repository-wide code ownership.
- Correct the pnpm engine key and raise its minimum version.

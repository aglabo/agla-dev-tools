---
title: "agla-dev-tools Change Log"
version: "0.2.0"
date: 2026-12-28
tags:
  - release
summary: >
  v0.2.0 adds shared argument, path and temp file libraries, unifies lint target and config
  resolution in the runners, replaces jactionlint with arbitre, and updates CI and tool configs.
---

## [0.2.0] - 2026-12-28

### Features

- Add shared runner libraries, also available to `scripts/` through the `scripts/libs` symlink.
  - `args.lib.sh`: declarative argument parser.
  - `path.lib.sh`: path normalization and conversion for Git Bash and WSL.
  - `tempfile.lib.sh`: temporary file and directory creation.
- Resolve `markdownlint` and `textlint` targets from files, directories and globs.
  - `!` / `#` exclusions and gitignore filtering are supported.
- Search runner configs in `configs/`, the project root, then `global-configs/`.
- Add `--gitbash` to `run-shellspec.sh`, and accept directories in `shellspec-exec.sh`.
- Replace `jactionlint` with `arbitre` in `run-actionlint.sh`.
- Scan all paths in one call in `run-betterleaks.sh`, and rework `--staged` / `--outgoing`.

### Refactor

- Parse options with `args.lib.sh` in the runners and scripts.
  - Add `-h` / `--help` to `setup-dev-env.sh`.
- Report a missing template or a failed AI command as an error in `prepare-commit-msg.sh`.
- Change the library API. Update any code that sources `runners/libs/`.
  - `normalize_path` is renamed to `to_slash_path`.
  - The new `normalize_path` accepts only paths under allowed directories.
  - `resolve_config_file` and `resolve_global_configdir` are replaced by `resolve_configs`.

### Documentation

- Update `README.md`, `README.ja.md`, `CONTRIBUTING.md` and `CONTRIBUTING.ja.md`.
  - Cover `arbitre`, `shfmt` through `dprint`, the config lookup order and the pre-push hook.

### Configuration

- Bump the `ci-platform` reusable workflows from v0.9.2 to v0.10.0.
- Limit Dependabot to security updates. Renovate manages version updates.
- Bump the `dprint` plugins, `pnpm` (12.31.0) and `rimraf` (^6.1.6).
- Allow the `revert` commit type in `commitlint`.
- Remove the explicit `shellcheck` severity, and exclude English documents from `textlint`.
- Reorganize the `.gitignore` allowlist.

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

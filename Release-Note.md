---
title: "agla-dev-tools Release Notes"
version: "0.2.0"
date: 2026-12-28
tags:
  - release
summary: >
  v0.2.0 makes the lint runners easier to target, replaces jactionlint with arbitre,
  and updates the documentation.
---

## agla-dev-tools v0.2.0

This release makes the runners easier to use, and changes the GitHub Actions linter to `arbitre`.

### Changes

- Replace `jactionlint` with `arbitre` for GitHub Actions linting. Install `arbitre` before you run `lint:gha`.
- Lint files, directories or globs with `markdownlint` and `textlint`, and exclude targets with `!` or `#`.
- Find runner configs in `configs/`, the project root, then `global-configs/`.
- Add the `--gitbash` option to run ShellSpec on Git Bash instead of WSL.
- Improve secret scanning with `betterleaks`, including staged and outgoing changes.
- Add `-h` / `--help` to the development environment setup script.
- Update `README.md` and `CONTRIBUTING.md` for the new tools and the pre-push hook.

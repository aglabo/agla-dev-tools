---
title: "agla-dev-tools Release Notes"
version: "0.1.2"
date: 2026-12-07
tags:
  - release
summary: >
  v0.1.2 adds a betterleaks runner and cross-env wrappers,
  unifies runner config resolution, and updates the documentation.
---

## agla-dev-tools v0.1.2

This release improves the runners and command-line wrappers, and refreshes the documentation.

### Changes

- Add a `betterleaks` runner and use it for secret scanning in the pre-commit hook.
- Add `cross-env` wrapper scripts for POSIX and Windows.
- Unify config resolution in the runners: local configs take priority over global configs.
- Exit with code 78 and a clear message when a runner cannot find its config.
- Consolidate the Node.js wrappers in `bin/` into shared runners.
- Change the default AI model of the commit message hook to `opus`.
- Rewrite `README.md` and `CONTRIBUTING.md` as package documentation.

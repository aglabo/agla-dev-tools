<!-- markdownlint-disable first-line-h1 -->

English | [日本語](README.ja.md)

# agla-dev-tools

Development tools management package for aglabo projects.
It bundles tool wrappers (`bin/`) and lint/test runners (`runners/`).
It also provides shared tool configs (`configs/`) and Git hooks.

---

## Features

<!-- textlint-disable ja-technical-writing/max-comma -->

- Tool wrappers in `bin/` that delegate to the shared runner `bin/libs/run-node-bin`
  - POSIX shell and Windows `.cmd` (no bash needed on Windows)
  - `commitlint`, `concurrently`, `cross-env`, `ls-lint`, `rimraf`, `secretlint`
- Runner scripts in `runners/` for linting, testing, and secret scanning
  - `arbitre`, `ghalint`, `markdownlint`, `shellcheck`, `shellspec`, `textlint`, `betterleaks`
- Shared tool configs in `configs/` (git-cliff, commitlint, shellcheck)
  - A runner looks for its config in `configs/` or the project root, then in `global-configs/`
    under `${XDG_CONFIG_HOME}` or `~/.config`
- Git hooks powered by `lefthook`
  - `pre-commit`: secret scanning with `betterleaks` and `secretlint`, actions lock check, and document lint
  - `pre-push`: secret scanning of outgoing commits with `betterleaks`, and actions lock check
  - `prepare-commit-msg`: AI-generated commit message draft (`scripts/prepare-commit-msg.sh`)
  - `commit-msg`: Conventional Commits check with `commitlint`

<!-- textlint-enable ja-technical-writing/max-comma -->

## Getting Started

Requirements: Node.js 24+, pnpm 12+, and bash.

```bash
git clone https://github.com/aglabo/agla-dev-tools.git
cd agla-dev-tools
pnpm install # the `prepare` script runs scripts/setup-dev-env.sh
```

`scripts/setup-dev-env.sh` sets up the local environment (lefthook hooks, shellspec, aglabo tools).
It does nothing in CI.

## Commands

| Command                                     | Description                                |
| ------------------------------------------- | ------------------------------------------ |
| `pnpm run scan:secrets`                     | Scan for secrets (secretlint, betterleaks) |
| `pnpm run lint:sh`                          | Lint shell scripts (shellcheck)            |
| `pnpm run test:sh` / `pnpm run test:sh:all` | Run ShellSpec tests                        |
| `pnpm run lint:gha`                         | Lint GitHub Actions (arbitre, ghalint)     |
| `pnpm run lint:text` / `lint:markdown`      | Lint documents (textlint, markdownlint)    |
| `pnpm run lint:spells`                      | Spell check (cspell)                       |
| `pnpm run check:dprint` / `format:dprint`   | Check / format with dprint                 |

## Included Tools

| Tool         | Description                                    |
| ------------ | ---------------------------------------------- |
| lefthook     | Git hook manager                               |
| commitlint   | Commit message format linting                  |
| betterleaks  | Detects secrets and credentials in the repo    |
| secretlint   | Static analysis tool to catch secrets in files |
| ls-lint      | File and directory name linting                |
| shellcheck   | Static analysis for shell scripts              |
| shfmt        | Shell script formatter (dprint plugin)         |
| shellspec    | BDD testing framework for shell scripts        |
| arbitre      | GitHub Actions workflow linter                 |
| ghalint      | GitHub Actions security linter                 |
| actions-lock | `gh` extension that checks the actions lock    |
| textlint     | Text linting for documents                     |
| markdownlint | Markdown linting                               |
| cspell       | Spellchecker for code and documentation        |
| dprint       | Code formatter                                 |

> **Note**
> `commitlint`, `concurrently`, `cross-env`, `ls-lint`, `rimraf`, and `secretlint` are installed by pnpm.
> `shfmt` is loaded by dprint as a plugin.
> The other tools are installed separately and must be available on `PATH`
> (`actions-lock` is installed with `gh extension install github/gh-actions-lock`).

## Release Notes

See [Release-Note.md](./Release-Note.md) for the changes in each release.

## License

This project is licensed under the MIT License.
For more details, see [LICENSE](./LICENSE).

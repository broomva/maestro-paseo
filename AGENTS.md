# Maestro for Paseo: agent primer

Maestro as a Paseo plugin: work is a folder with a `_work.md` contract, a dispatch is a Paseo agent in its own
worktree, and a finished run waits at **Needs you** for the owner's gate. `README.md` describes the model and
`CONTRIBUTING.md` the setup.

This file stands alone. Codex and Antigravity load no primer from the folders above this
repository, so nothing here relies on one. `CLAUDE.md` holds `@AGENTS.md`: edit this file only.

## Before a change

- Run `npm run check` before a commit. It runs the typecheck, Biome and the tests (`bun test`), so Node 22 or later and Bun 1.2 or later are both needed.
- CI installs with `npm ci`: `package-lock.json` is the tracked lockfile. Do not commit a `bun.lock`.
- Branch off `main` before the first edit. A change lands through a pull request on `broomva/maestro-paseo`; do not push to `main`.

## What the files here do not say

- The README of `broomva/maestro` calls that repository the Rust successor to this plugin. Before adding a feature here, confirm that the ticket names this repository and not the successor.
- `docs/` holds several hundred screenshots and design pictures that pull requests cite as evidence. Add new evidence beside them; do not rename or delete existing files.
- `.gitleaks.toml` configures the secret scan. A finding is fixed at its cause, not allow-listed to pass.

## Boundaries

- This repository is public. Keep credentials, client or personal data, and text from a private repository out of its files, commit messages and pull requests.
- Owner: Broomva. Work is tracked as a ticket in the Broomva team in Linear; name the ticket in the branch and in the pull request.

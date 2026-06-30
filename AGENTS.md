# AGENTS.md

## Cursor Cloud specific instructions

This repository is a [Mintlify](https://mintlify.com) documentation site. Content lives in `*.mdx` files and the navigation/config is in `docs.json` (Mintlify's newer config format; there is no `mint.json`). There is no build step, test suite, or lint script — the "application" is the live docs preview.

### Running the docs preview
- Start the dev server from the repo root (where `docs.json` lives): `mintlify dev` (serves on `http://localhost:3000`, redirects `/` → `/welcome`). Edits to `.mdx` files hot-reload in the browser.
- `mintlify` is installed globally into `$HOME/.npm-global` and that `bin` dir is added to `PATH` via `~/.bashrc`, so the `mintlify` command is available in new login shells.

### Gotchas
- Do NOT run `npm config set prefix ...` — a persisted prefix in `~/.npmrc` is incompatible with the preinstalled nvm and makes every shell print a warning. The update script installs Mintlify with an inline `--prefix` flag instead, which avoids polluting `~/.npmrc`.
- To validate broken links / config, run `mintlify broken-links`.

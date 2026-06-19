# Local Submodule Distribution Design

## Goal

Distribute the customized `opencode-claude-auth` plugin without publishing it to a package registry. The plugin should load from the local dotfiles checkout, while the source repo remains easy to sync with the original upstream project.

## Repository Model

Create a public GitHub repository at `git@github.com:luizbafilho/opencode-claude-auth.git`.

The plugin repository should use these remotes:

```text
origin    git@github.com:luizbafilho/opencode-claude-auth.git
upstream  https://github.com/griffinmartin/opencode-claude-auth.git
```

`origin` is the personal distributable fork. `upstream` remains the original project for future updates.

## Dotfiles Layout

Add the personal repo as a git submodule in dotfiles:

```text
/Users/luiz/.dotfiles/opencode/plugins/opencode-claude-auth
```

This keeps plugin source and built artifacts versioned independently while allowing dotfiles to pin the exact plugin revision.

## OpenCode Configuration

Update `/Users/luiz/.dotfiles/opencode/config/base.json` so opencode loads the local plugin file instead of the registry package:

```json
{
  "plugin": [
    "superpowers@git+https://github.com/obra/superpowers.git#f2cbfbefebbfef77321e4c9abc9e949826bea9d7",
    "../plugins/opencode-claude-auth/opencode-claude-auth.js"
  ]
}
```

The plugin path is relative to the config file location and avoids hardcoding a user-specific absolute path.

## Setup Flow

1. Create the public GitHub repo.
2. Set the current plugin repo `origin` to the personal repo and add the original project as `upstream`.
3. Push the current customized branch to the personal repo.
4. Add the personal repo as a submodule under `/Users/luiz/.dotfiles/opencode/plugins/opencode-claude-auth`.
5. Build the plugin in the submodule so `opencode-claude-auth.js` and `dist/` are available to opencode.
6. Update dotfiles config to load the local submodule path.

## Upstream Sync Flow

Sync upstream changes inside the plugin repo:

```bash
git fetch upstream
git checkout main
git merge upstream/main
npm exec --yes --package=pnpm@10.32.1 -- pnpm test
npm exec --yes --package=pnpm@10.32.1 -- pnpm run build
npm exec --yes --package=pnpm@10.32.1 -- pnpm run lint
git push origin main
```

Then update the dotfiles submodule pointer:

```bash
git -C /Users/luiz/.dotfiles/opencode/plugins/opencode-claude-auth pull
git -C /Users/luiz/.dotfiles add opencode/plugins/opencode-claude-auth
```

## Security

- The public repo contains source code only, not credentials.
- No `auth.json`, `.credentials.json`, debug logs, Keychain exports, access tokens, or refresh tokens should be committed.
- Dotfiles should reference the plugin path only. Account selection remains runtime configuration through environment variables such as `OPENCODE_CLAUDE_AUTH_KEYCHAIN_SERVICE`.
- Loading from a local file keeps the exact code auditable before opencode starts.

## Validation

- Plugin repo tests, build, and lint pass before pushing to the personal repo.
- Dotfiles config points to the local submodule path.
- opencode starts after restart and loads the local plugin instead of `opencode-claude-auth@v1.5.4`.

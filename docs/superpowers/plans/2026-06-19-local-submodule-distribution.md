# Local Submodule Distribution Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Publish the customized plugin to a public personal GitHub repo and load it locally through the dotfiles plugin submodule.

**Architecture:** The plugin repository remains independently versioned with `origin` pointing to `luizbafilho/opencode-claude-auth` and `upstream` pointing to `griffinmartin/opencode-claude-auth`. Dotfiles pins a specific plugin revision as a submodule under `opencode/plugins/opencode-claude-auth`, and opencode loads the local built plugin file from `opencode/config/base.json`.

**Tech Stack:** Git, GitHub CLI (`gh`), opencode JSON config, git submodules, TypeScript plugin build via `pnpm` invoked through `npm exec --yes --package=pnpm@10.32.1 -- pnpm` when `pnpm` is not on PATH.

---

## File Structure

- Modify plugin repo git metadata: remotes only; no source file changes expected beyond existing feature work.
- Create public GitHub repository: `luizbafilho/opencode-claude-auth`.
- Modify `/Users/luiz/.dotfiles/.gitmodules`: submodule entry for `opencode/plugins/opencode-claude-auth`.
- Add `/Users/luiz/.dotfiles/opencode/plugins/opencode-claude-auth`: git submodule checkout.
- Modify `/Users/luiz/.dotfiles/opencode/config/base.json`: replace registry plugin entry with local relative plugin path.
- Create `/Users/luiz/.dotfiles/opencode/plugins/README.md`: document plugin submodule setup, update, build, and upstream sync commands.

## Task 1: Prepare And Publish Personal Plugin Repo

**Files:**
- Modify git remotes in `/Users/luiz/Workspaces/personal/opencode-claude-auth`
- No source file edits expected

- [ ] **Step 1: Inspect repo state before any GitHub change**

Run:

```bash
git status --short
git branch --show-current
git remote -v
git log --oneline -5
```

Expected before continuing:

```text
Current branch is keychain-service-env.
Current origin points to https://github.com/griffinmartin/opencode-claude-auth.
Working tree has the existing feature changes and spec/plan docs.
```

- [ ] **Step 2: Verify plugin repo before publishing**

Run:

```bash
npm exec --yes --package=pnpm@10.32.1 -- pnpm test
npm exec --yes --package=pnpm@10.32.1 -- pnpm run build
npm exec --yes --package=pnpm@10.32.1 -- pnpm run lint
```

Expected: all commands pass. If any command fails, stop and fix before publishing.

- [ ] **Step 3: Create the public GitHub repository**

Run:

```bash
gh repo create luizbafilho/opencode-claude-auth --public --source=. --remote=personal --description "Personal distribution fork of opencode-claude-auth" --confirm
```

Expected: GitHub repository exists and a `personal` remote is added.

If the repository already exists, run:

```bash
git remote add personal git@github.com:luizbafilho/opencode-claude-auth.git
```

If `personal` already exists, verify it with:

```bash
git remote get-url personal
```

Expected URL:

```text
git@github.com:luizbafilho/opencode-claude-auth.git
```

- [ ] **Step 4: Rename remotes to final shape**

Run:

```bash
git remote rename origin upstream
git remote rename personal origin
git remote set-url origin git@github.com:luizbafilho/opencode-claude-auth.git
git remote set-url upstream https://github.com/griffinmartin/opencode-claude-auth.git
git remote -v
```

Expected:

```text
origin    git@github.com:luizbafilho/opencode-claude-auth.git (fetch)
origin    git@github.com:luizbafilho/opencode-claude-auth.git (push)
upstream  https://github.com/griffinmartin/opencode-claude-auth.git (fetch)
upstream  https://github.com/griffinmartin/opencode-claude-auth.git (push)
```

- [ ] **Step 5: Commit plugin changes only with explicit user approval**

Because this step creates a commit, ask for explicit approval before running it. If approved, run:

```bash
git status --short
git diff -- README.md installation.md src/index.ts src/index.test.ts src/keychain.ts src/keychain.test.ts docs/superpowers/specs/2026-06-18-keychain-service-env-design.md docs/superpowers/specs/2026-06-19-local-submodule-distribution-design.md docs/superpowers/plans/2026-06-18-keychain-service-env.md docs/superpowers/plans/2026-06-19-local-submodule-distribution.md
git add README.md installation.md src/index.ts src/index.test.ts src/keychain.ts src/keychain.test.ts docs/superpowers/specs/2026-06-18-keychain-service-env-design.md docs/superpowers/specs/2026-06-19-local-submodule-distribution-design.md docs/superpowers/plans/2026-06-18-keychain-service-env.md docs/superpowers/plans/2026-06-19-local-submodule-distribution.md
git commit -m "Pin Claude auth to explicit Keychain services"
```

Expected: one commit containing the credential-service env override and distribution docs/plans.

- [ ] **Step 6: Push only with explicit user approval**

Because this step publishes code, ask for explicit approval before running it. If approved, run:

```bash
git push -u origin keychain-service-env
```

Expected: branch exists on `luizbafilho/opencode-claude-auth`.

## Task 2: Add Plugin Repo As Dotfiles Submodule

**Files:**
- Modify: `/Users/luiz/.dotfiles/.gitmodules`
- Add submodule: `/Users/luiz/.dotfiles/opencode/plugins/opencode-claude-auth`

- [ ] **Step 1: Inspect dotfiles state**

Run in `/Users/luiz/.dotfiles`:

```bash
git status --short
git branch --show-current
git remote -v
```

Expected: branch is `main`. Any unrelated dirty files must be noted and left untouched.

- [ ] **Step 2: Ensure target submodule path is free**

Run:

```bash
test ! -e opencode/plugins/opencode-claude-auth
```

Expected: command exits 0. If the path exists, stop and inspect it before continuing.

- [ ] **Step 3: Add the submodule**

Run:

```bash
git submodule add git@github.com:luizbafilho/opencode-claude-auth.git opencode/plugins/opencode-claude-auth
```

Expected: `.gitmodules` is created or updated, and `opencode/plugins/opencode-claude-auth` is a submodule checkout.

- [ ] **Step 4: Checkout the published feature branch inside the submodule**

Run:

```bash
git -C opencode/plugins/opencode-claude-auth fetch origin
git -C opencode/plugins/opencode-claude-auth checkout keychain-service-env
```

Expected: submodule points at the feature branch commit that contains `OPENCODE_CLAUDE_AUTH_KEYCHAIN_SERVICE`.

- [ ] **Step 5: Build the submodule plugin**

Run:

```bash
npm exec --yes --package=pnpm@10.32.1 -- pnpm --dir opencode/plugins/opencode-claude-auth install --frozen-lockfile
npm exec --yes --package=pnpm@10.32.1 -- pnpm --dir opencode/plugins/opencode-claude-auth run build
```

Expected: `opencode/plugins/opencode-claude-auth/opencode-claude-auth.js` exists and build passes.

## Task 3: Update Dotfiles OpenCode Config And Docs

**Files:**
- Modify: `/Users/luiz/.dotfiles/opencode/config/base.json`
- Create or modify: `/Users/luiz/.dotfiles/opencode/plugins/README.md`

- [ ] **Step 1: Re-read files before editing**

Read:

```text
/Users/luiz/.dotfiles/opencode/config/base.json
/Users/luiz/.dotfiles/opencode/plugins/README.md if it exists
```

Expected: `base.json` currently contains `opencode-claude-auth@v1.5.4`.

- [ ] **Step 2: Update plugin entry in base config**

Replace this entry in `/Users/luiz/.dotfiles/opencode/config/base.json`:

```json
"opencode-claude-auth@v1.5.4"
```

with:

```json
"../plugins/opencode-claude-auth/opencode-claude-auth.js"
```

Full expected plugin block:

```json
"plugin": [
  "superpowers@git+https://github.com/obra/superpowers.git#f2cbfbefebbfef77321e4c9abc9e949826bea9d7",
  "../plugins/opencode-claude-auth/opencode-claude-auth.js"
]
```

- [ ] **Step 3: Add local plugin README**

Create `/Users/luiz/.dotfiles/opencode/plugins/README.md` with:

```md
# OpenCode Plugins

Local plugins loaded by `~/.dotfiles/opencode/config/base.json`.

## opencode-claude-auth

`opencode-claude-auth` is pinned as a git submodule at `opencode/plugins/opencode-claude-auth` and loaded from its built `opencode-claude-auth.js` entrypoint. The source repo is `git@github.com:luizbafilho/opencode-claude-auth.git`; the original upstream is `https://github.com/griffinmartin/opencode-claude-auth.git`.

Install or update submodules:

```bash
git submodule update --init --recursive
```

Build the plugin after cloning or updating:

```bash
npm exec --yes --package=pnpm@10.32.1 -- pnpm --dir opencode/plugins/opencode-claude-auth install --frozen-lockfile
npm exec --yes --package=pnpm@10.32.1 -- pnpm --dir opencode/plugins/opencode-claude-auth run build
```

Sync the plugin fork with upstream from inside the submodule:

```bash
git fetch upstream
git checkout main
git merge upstream/main
npm exec --yes --package=pnpm@10.32.1 -- pnpm test
npm exec --yes --package=pnpm@10.32.1 -- pnpm run build
npm exec --yes --package=pnpm@10.32.1 -- pnpm run lint
git push origin main
```

After updating the submodule commit, record the pointer in dotfiles:

```bash
git -C /Users/luiz/.dotfiles add opencode/plugins/opencode-claude-auth
```

Do not commit OAuth tokens, `auth.json`, `.credentials.json`, Keychain exports, or debug logs.
```

- [ ] **Step 4: Validate JSON**

Run:

```bash
node -e 'JSON.parse(require("node:fs").readFileSync("opencode/config/base.json", "utf8")); console.log("valid json")'
```

Expected: `valid json`.

- [ ] **Step 5: Validate local plugin entrypoint exists**

Run:

```bash
test -f opencode/plugins/opencode-claude-auth/opencode-claude-auth.js
```

Expected: command exits 0.

## Task 4: Verify Dotfiles And Integration State

**Files:**
- Verify dotfiles and plugin repo state.

- [ ] **Step 1: Verify plugin tests/build/lint from submodule**

Run:

```bash
npm exec --yes --package=pnpm@10.32.1 -- pnpm --dir opencode/plugins/opencode-claude-auth test
npm exec --yes --package=pnpm@10.32.1 -- pnpm --dir opencode/plugins/opencode-claude-auth run build
npm exec --yes --package=pnpm@10.32.1 -- pnpm --dir opencode/plugins/opencode-claude-auth run lint
```

Expected: all commands pass.

- [ ] **Step 2: Verify dotfiles diff**

Run in `/Users/luiz/.dotfiles`:

```bash
git status --short
git diff -- .gitmodules opencode/config/base.json opencode/plugins/README.md
git diff --submodule
```

Expected: changes include `.gitmodules`, local plugin config path, plugins README, and submodule pointer only.

- [ ] **Step 3: Commit dotfiles changes only with explicit user approval**

Because this step creates a commit, ask for explicit approval before running it. If approved, run in `/Users/luiz/.dotfiles`:

```bash
git add .gitmodules opencode/config/base.json opencode/plugins/README.md opencode/plugins/opencode-claude-auth
git commit -m "Load Claude auth plugin from local submodule"
```

Expected: one dotfiles commit.

- [ ] **Step 4: Push dotfiles only with explicit user approval**

Because this step publishes dotfiles changes, ask for explicit approval before running it. If approved, run:

```bash
git push origin main
```

Expected: dotfiles main branch updated.

- [ ] **Step 5: Restart note**

Tell the user:

```text
Restart opencode after this config change; running sessions keep the old plugin list.
```

## Self-Review

- Spec coverage: the plan covers public repo creation, plugin remotes, submodule addition, dotfiles config update, build requirements, upstream sync docs, security constraints, and opencode restart note.
- Placeholder scan: no TBD/TODO placeholders remain; steps include exact commands and expected outcomes.
- Type consistency: the local plugin path is consistently `../plugins/opencode-claude-auth/opencode-claude-auth.js`, and the repo name is consistently `luizbafilho/opencode-claude-auth`.

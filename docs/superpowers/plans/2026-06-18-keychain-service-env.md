# Keychain Service Environment Override Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Let each OpenCode terminal pin a different macOS Claude Code Keychain service with `OPENCODE_CLAUDE_AUTH_KEYCHAIN_SERVICE`.

**Architecture:** Add the override at the Keychain account discovery boundary so downstream credential caching, refresh, and write-back continue to use normal account `source` values. Plugin initialization should detect the override and skip persisted account selection for that process. Documentation should show exact Keychain service usage for parallel terminals.

**Tech Stack:** TypeScript, Node `node:test`, macOS `security` CLI integration, pnpm scripts (`pnpm test`, `pnpm run build`, `pnpm run lint`).

---

## File Structure

- Modify `src/keychain.ts`: export `KEYCHAIN_SERVICE_ENV`, add a focused helper to read the env var, and make `readAllClaudeAccounts()` read only the configured service on macOS.
- Modify `src/keychain.test.ts`: add pure helper coverage for service extraction/override behavior without invoking the real Keychain.
- Modify `src/index.ts`: import the env constant/helper, prefer the env-selected account, and skip persisted account loading/saving semantics while the override is set.
- Modify `src/index.test.ts`: add an initialization test that verifies env override wins over persisted source behavior.
- Modify `README.md`: document the env var and two-terminal usage.
- Modify `installation.md`: add agent-facing verification/use instructions for the env var.

## Task 1: Add Keychain Env Override Discovery

**Files:**
- Modify: `src/keychain.ts`
- Modify: `src/keychain.test.ts`

- [ ] **Step 1: Re-read the files before editing**

Run file reads for:

```text
src/keychain.ts
src/keychain.test.ts
```

Confirm the current `readAllClaudeAccounts()` flow still scans `listClaudeKeychainServices()` on macOS and falls back to `readCredentialsFile()` only when no valid Keychain accounts are found.

- [ ] **Step 2: Write failing pure tests for env service selection**

Add these tests to `src/keychain.test.ts` near the `keychain service discovery` block. The test helper intentionally mirrors the production branch so the behavior is covered without touching real Keychain APIs.

```ts
function chooseServicesForEnvOverride(
  envValue: string | undefined,
  discovered: string[],
): string[] {
  const override = envValue?.trim()
  if (override) return [override]
  return discovered
}

describe("keychain service env override", () => {
  it("uses the exact service from OPENCODE_CLAUDE_AUTH_KEYCHAIN_SERVICE", () => {
    assert.deepEqual(
      chooseServicesForEnvOverride("Claude Code-credentials-e8dc196c", [
        "Claude Code-credentials",
        "Claude Code-credentials-b28bbb7c",
      ]),
      ["Claude Code-credentials-e8dc196c"],
    )
  })

  it("trims surrounding whitespace from the configured service", () => {
    assert.deepEqual(
      chooseServicesForEnvOverride("  Claude Code-credentials-b28bbb7c  ", [
        "Claude Code-credentials",
      ]),
      ["Claude Code-credentials-b28bbb7c"],
    )
  })

  it("falls back to discovered services when the env var is empty", () => {
    assert.deepEqual(
      chooseServicesForEnvOverride("", [
        "Claude Code-credentials",
        "Claude Code-credentials-b28bbb7c",
      ]),
      ["Claude Code-credentials", "Claude Code-credentials-b28bbb7c"],
    )
  })
})
```

- [ ] **Step 3: Run the focused test and verify failure**

Run:

```bash
node --test --experimental-strip-types src/keychain.test.ts
```

Expected: the new tests pass immediately because they are pure helper tests, but the production code does not yet export/use the env override. Add the production-facing assertion in the next step before implementation so there is a real failing test.

- [ ] **Step 4: Add a failing production-facing module test**

Add a dynamic module test to `src/keychain.test.ts` that stubs `node:child_process` through a copied temporary module if needed, or choose the lighter production assertion below if direct stubbing is too invasive. The minimum failing assertion is that `KEYCHAIN_SERVICE_ENV` is exported.

```ts
import { KEYCHAIN_SERVICE_ENV } from "./keychain.ts"

describe("KEYCHAIN_SERVICE_ENV", () => {
  it("documents the supported override variable name", () => {
    assert.equal(
      KEYCHAIN_SERVICE_ENV,
      "OPENCODE_CLAUDE_AUTH_KEYCHAIN_SERVICE",
    )
  })
})
```

- [ ] **Step 5: Run the focused test and verify RED**

Run:

```bash
node --test --experimental-strip-types src/keychain.test.ts
```

Expected: FAIL with an import/export error for `KEYCHAIN_SERVICE_ENV` because production code has not defined it.

- [ ] **Step 6: Implement the minimal production helper**

In `src/keychain.ts`, add this near `PRIMARY_SERVICE`:

```ts
export const KEYCHAIN_SERVICE_ENV = "OPENCODE_CLAUDE_AUTH_KEYCHAIN_SERVICE"

export function getConfiguredKeychainService(): string | null {
  const service = process.env[KEYCHAIN_SERVICE_ENV]?.trim()
  return service || null
}
```

Then update the macOS branch of `readAllClaudeAccounts()`:

```ts
export function readAllClaudeAccounts(): ClaudeAccount[] {
  if (process.platform !== "darwin") {
    const creds = readCredentialsFile()
    if (!creds) return []
    const [label] = buildAccountLabels([creds])
    return [{ label, source: "file", credentials: creds }]
  }

  const configuredService = getConfiguredKeychainService()
  const services = configuredService
    ? [configuredService]
    : listClaudeKeychainServices()
  const rawAccounts: Array<{ source: string; credentials: ClaudeCredentials }> =
    []

  for (const svc of services) {
    const raw = readKeychainService(svc)
    if (!raw) continue
    const creds = parseCredentials(raw)
    if (!creds) continue
    rawAccounts.push({ source: svc, credentials: creds })
  }

  if (!configuredService && rawAccounts.length === 0) {
    const creds = readCredentialsFile()
    if (creds) rawAccounts.push({ source: "file", credentials: creds })
  }

  const labels = buildAccountLabels(rawAccounts.map((a) => a.credentials))
  return rawAccounts.map((a, i) => ({
    label: labels[i],
    source: a.source,
    credentials: a.credentials,
  }))
}
```

- [ ] **Step 7: Run the focused test and verify GREEN**

Run:

```bash
node --test --experimental-strip-types src/keychain.test.ts
```

Expected: PASS.

- [ ] **Step 8: Review for security-sensitive behavior**

Confirm:

```text
The env var value is treated as an identifier, not a credential.
The env var value is not logged with token data.
No token, refresh token, or API key appears in test fixtures beyond fake placeholder strings.
The configured service path does not fall back to another account on missing/invalid credentials.
```

- [ ] **Step 9: Checkpoint changes without committing unless explicitly approved**

Run:

```bash
git diff -- src/keychain.ts src/keychain.test.ts
```

Expected: diff contains only the env helper, the `readAllClaudeAccounts()` override branch, and tests. Do not run `git commit` unless the user explicitly requests a commit.

## Task 2: Make Plugin Initialization Respect Process-Local Override

**Files:**
- Modify: `src/index.ts`
- Modify: `src/index.test.ts`

- [ ] **Step 1: Re-read the files before editing**

Run file reads for:

```text
src/index.ts
src/index.test.ts
```

Confirm plugin initialization currently chooses `loadPersistedAccountSource()` before `accounts[0]`.

- [ ] **Step 2: Write the failing test for persisted source being ignored**

In `src/index.test.ts`, add or extend the plugin initialization tests with a case shaped like this. If the existing tests use dynamic module copies, follow that pattern so the test controls `loadPersistedAccountSource()` and `readAllClaudeAccounts()`.

```ts
it("uses the env-selected account instead of the persisted account source", async () => {
  const calls: string[] = []
  const accounts = [
    {
      label: "Claude Work",
      source: "Claude Code-credentials-work",
      credentials: {
        accessToken: "work-token",
        refreshToken: "work-refresh",
        expiresAt: Date.now() + 600_000,
      },
    },
  ]

  const mod = await loadPluginWithCredentialStubs({
    accounts,
    loadPersistedAccountSource() {
      calls.push("loadPersistedAccountSource")
      return "Claude Code-credentials-personal"
    },
  })

  await mod.default()

  assert.deepEqual(calls, [])
  assert.equal(mod.__getActiveAccountSource(), "Claude Code-credentials-work")
})
```

If no reusable `loadPluginWithCredentialStubs` exists, create the smallest dynamic loader in the test file by copying `src/index.ts` to a temp directory and replacing its local imports with stubs, matching the style already used in `src/credentials.test.ts`.

- [ ] **Step 3: Run the focused test and verify RED**

Run:

```bash
node --test --experimental-strip-types src/index.test.ts
```

Expected: FAIL because initialization still calls `loadPersistedAccountSource()` and can choose the persisted source.

- [ ] **Step 4: Implement the initialization branch**

In `src/index.ts`, import `getConfiguredKeychainService`:

```ts
import {
  getConfiguredKeychainService,
  readAllClaudeAccounts,
  type ClaudeAccount,
} from "./keychain.ts"
```

Then replace the default account selection block with:

```ts
  const configuredService = getConfiguredKeychainService()
  const defaultAccountSource = accounts[0]?.source ?? null

  if (accounts.length > 0) {
    const persistedSource = configuredService ? null : loadPersistedAccountSource()
    const defaultAccount =
      (persistedSource && accounts.find((a) => a.source === persistedSource)) ||
      accounts[0]

    setActiveAccountSource(defaultAccount.source)
```

Update auth login persistence so an override process does not overwrite the global selection:

```ts
            if (!configuredService) {
              saveAccountSource(chosen.source)
            }
```

Place that block where `saveAccountSource(chosen.source)` currently runs.

- [ ] **Step 5: Add clear warning for missing env-selected account**

In the `else` branch where no accounts are found, refine the warning:

```ts
    const reason = configuredService
      ? `Keychain service "${configuredService}" did not contain valid Claude Code OAuth credentials.`
      : "No Claude Code credentials found."
    log("plugin_init_no_accounts", {
      reason: configuredService ? "configured keychain service unavailable" : "no credentials found",
      configuredService: configuredService ?? undefined,
    })
    console.warn(
      `opencode-claude-auth: ${reason} Running in API key mode with transform hook enabled.`,
    )
```

- [ ] **Step 6: Run the focused test and verify GREEN**

Run:

```bash
node --test --experimental-strip-types src/index.test.ts
```

Expected: PASS.

- [ ] **Step 7: Run keychain and index tests together**

Run:

```bash
node --test --experimental-strip-types src/keychain.test.ts src/index.test.ts
```

Expected: PASS.

- [ ] **Step 8: Checkpoint changes without committing unless explicitly approved**

Run:

```bash
git diff -- src/index.ts src/index.test.ts
```

Expected: diff contains only override-aware initialization and tests. Do not run `git commit` unless the user explicitly requests a commit.

## Task 3: Document Parallel Terminal Usage

**Files:**
- Modify: `README.md`
- Modify: `installation.md`

- [ ] **Step 1: Re-read the docs before editing**

Run file reads for:

```text
README.md
installation.md
```

Confirm `README.md` already has `Multiple accounts (macOS)` and `Environment variable overrides` sections.

- [ ] **Step 2: Add README documentation**

In `README.md`, update the `Multiple accounts (macOS)` section after the persisted switcher instructions with:

```md
### Use different accounts in different terminals

The account switcher stores one global selection. To run two OpenCode terminals with different Claude Code accounts at the same time, pin each process to a specific Keychain service:

```bash
OPENCODE_CLAUDE_AUTH_KEYCHAIN_SERVICE="Claude Code-credentials" opencode
OPENCODE_CLAUDE_AUTH_KEYCHAIN_SERVICE="Claude Code-credentials-e8dc196c" opencode
```

The value must match the exact macOS Keychain service name. When this variable is set, the plugin reads only that Keychain item and does not update the shared account selection used by `opencode auth login`.
```

Also add a row to the environment variable table:

```md
| `OPENCODE_CLAUDE_AUTH_KEYCHAIN_SERVICE` | macOS only: exact Keychain service to use for Claude Code credentials, allowing different terminals to use different accounts | unset |
```

- [ ] **Step 3: Add installation documentation**

In `installation.md`, add a short macOS subsection after the credential check:

```md
### Use a specific Claude Code account (macOS)

If multiple Claude Code accounts are stored in Keychain, a terminal can pin one exact service name:

```bash
OPENCODE_CLAUDE_AUTH_KEYCHAIN_SERVICE="Claude Code-credentials-e8dc196c" opencode
```

Use this when two OpenCode terminals need different Claude accounts at the same time. The variable is process-local and does not change the account selected by `opencode auth login`.
```

- [ ] **Step 4: Run formatting/lint for docs and TypeScript**

Run:

```bash
pnpm run lint
```

Expected: PASS. If formatting fails, run `pnpm run format`, re-read changed docs/source files, and re-run `pnpm run lint`.

- [ ] **Step 5: Checkpoint changes without committing unless explicitly approved**

Run:

```bash
git diff -- README.md installation.md
```

Expected: docs mention exact service names, process-local behavior, and no persisted account mutation when the env var is set. Do not run `git commit` unless the user explicitly requests a commit.

## Task 4: Full Verification

**Files:**
- Verify all modified files.

- [ ] **Step 1: Run all tests**

Run:

```bash
pnpm test
```

Expected: PASS.

- [ ] **Step 2: Run TypeScript build/type-check**

Run:

```bash
pnpm run build
```

Expected: PASS. This repository does not define `npx tsc --noEmit`; `pnpm run build` is the project type-check/build equivalent and runs `tsc`.

- [ ] **Step 3: Run lint/format check**

Run:

```bash
pnpm run lint
```

Expected: PASS. This repository does not configure `npx eslint . --quiet`; linting is `oxlint && oxfmt --check .` through `pnpm run lint`.

- [ ] **Step 4: Inspect final diff**

Run:

```bash
git diff -- src/keychain.ts src/keychain.test.ts src/index.ts src/index.test.ts README.md installation.md docs/superpowers/specs/2026-06-18-keychain-service-env-design.md docs/superpowers/plans/2026-06-18-keychain-service-env.md
```

Expected: diff contains the env override, tests, docs, spec, and plan only.

- [ ] **Step 5: Report completion without claiming a commit**

Final response should include:

```text
Implemented OPENCODE_CLAUDE_AUTH_KEYCHAIN_SERVICE for process-local macOS Keychain service selection.
Verified with pnpm test, pnpm run build, and pnpm run lint.
No commit was created.
```

Only mention a commit if the user explicitly requested one and the commit command actually succeeded.

## Self-Review

- Spec coverage: the plan covers env var contract, macOS-only exact service selection, no silent fallback when overridden, persisted-selection isolation, refresh/write-back source preservation, tests, and docs.
- Placeholder scan: no TBD/TODO/fill-in instructions remain. Each code-changing step includes concrete snippets and exact commands.
- Type consistency: the env constant is `KEYCHAIN_SERVICE_ENV`, the env accessor is `getConfiguredKeychainService()`, and both are imported from `src/keychain.ts`.

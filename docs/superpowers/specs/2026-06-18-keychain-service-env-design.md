# Keychain Service Environment Override Design

## Goal

Allow separate OpenCode terminals to use different Claude Code accounts at the same time on macOS. A terminal should be able to pin the exact macOS Keychain service that stores its Claude Code credentials without changing the account selected by another terminal.

## Environment Variable

Add `OPENCODE_CLAUDE_AUTH_KEYCHAIN_SERVICE`.

Example:

```bash
OPENCODE_CLAUDE_AUTH_KEYCHAIN_SERVICE="Claude Code-credentials-e8dc196c" opencode
```

The value is the exact Keychain service name passed to `security find-generic-password -s <service>`.

## Behavior

- When `OPENCODE_CLAUDE_AUTH_KEYCHAIN_SERVICE` is set on macOS, the plugin reads only that Keychain service and initializes a single Claude account from it.
- The override is process-local. It does not read from or write to `~/.local/share/opencode/claude-account-source.txt`.
- Token refresh and Keychain write-back use the same configured service, so rotated refresh tokens stay attached to the pinned account.
- If the configured service is missing, unreadable, or does not contain Claude OAuth credentials, the plugin logs/warns clearly and continues without Claude auth instead of silently using another account.
- When the environment variable is unset, the existing behavior remains unchanged: macOS discovers all `Claude Code-credentials*` entries, `opencode auth login` can switch accounts, and the selected account is persisted globally.
- Non-macOS behavior remains unchanged because this variable targets macOS Keychain service names.

## Alternatives Considered

1. Select by exact Keychain service name. This is deterministic and avoids ambiguity. This is the selected approach.
2. Select by account label, such as `Claude Max`. This is friendlier but ambiguous when multiple accounts share the same subscription tier.
3. Select by account index. This is simple but unstable if Keychain discovery order changes.

## Testing

- Unit test that the override reads a specific Keychain service without scanning all services.
- Unit test that invalid or missing override credentials produce no accounts rather than falling back to another account.
- Unit test or integration-level module test that plugin initialization prefers the env override over the persisted account source.
- Existing account switching, cache, refresh, and write-back tests should continue to pass.

## Documentation

Update `README.md` and `installation.md` with an example showing two terminals pinned to different Keychain services.

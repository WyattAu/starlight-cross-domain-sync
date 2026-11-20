# PATTERN_ADOPTION

Starlight plugin syncing dark/light theme preference across subdomains
via a cookie plus BroadcastChannel messaging.

| Pattern | Status | Evidence |
|---|---|---|
| T1 | adopted | src/sync-logic.ts:49 (parseBroadcastMessage: untrusted channel payload parsed once into a typed value or null) |
| T13 | adopted | src/sync-logic.ts:28 (pure resolveTheme decision core with no DOM access); src/theme-sync-script.ts:1 (generated imperative shell touches cookies, storage, and DOM) |

BroadcastChannel use here is a two-party notification channel with
last-write-wins by resolution order; it is not gossip (T37) and no
breaker (P51) applies to it.

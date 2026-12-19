# Grok usage fixture

`usage.json` comes from a Grok Build 2.0.25 session on 2026-12-19 that ran three shell commands and one subagent. The session and turn identifiers were replaced; the native counters are unchanged. Grok rewrites the file during a turn and adds the turn to `turns` when it ends. The subagent's own session directory held no `usage.json`: its calls are part of this session's eight.

Run `cargo test usage::` for offline parsing, schema round-trip, open-turn, inconsistent-counter, and host completion checks.

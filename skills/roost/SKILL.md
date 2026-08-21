---
name: roost
description: Search hotel availability and rates across the major global brands as clean JSON (read-only, no API key, booking excluded). Bootstraps the roost binary if it isn't installed, then drives it.
---

# roost

If `roost` isn't on `PATH`, install it:

```bash
uvx roost   # or: uv tool install roost
```

Then **let the binary teach you** — it's read-only, needs no auth, and is self-describing, so don't guess:

- `roost agent` — the full embedded usage contract (incl. the legitimacy boundary).
- `roost schema --json` — machine-readable command tree, exit codes, and conformance.
- Examples:
  - `roost search "kyoto" --check-in 2026-10-02 --nights 3 --json`
  - `roost dates "lisbon" --window 30 --nights 2 --dry-run --json`  # plan the request cost first
  - `roost dates "lisbon" --window 30 --nights 2 --json`   # the wedge: when is it available + cheapest
  - `roost rates "<property>" --location kyoto --nights 3 --json`
  - `roost brands --search hyatt --json`

Two things worth knowing before you drive it:

- **Read `scope` on every response.** `partial: true` means the answer was narrowed (e.g. per-source
  rates need `--backend serpapi`). Rates are metasearch lead-in prices, **not a booking guarantee** —
  say so when you report one.
- **`20 BLOCKED` ≠ `21 SCHEMA_DRIFT`.** 20 means throttled: stop and wait (`roost doctor` shows the
  cooldown); retrying deepens it. 21 means Google changed and roost needs an upgrade; retrying never
  helps. A too-soon call fails fast with `7` and a wait time rather than hanging — pass `--wait` to
  sleep instead.

Reads public, logged-out Google Hotels data at personal scale on a path `robots.txt` allows; **no
booking, no login, no evasion** — it self-throttles and circuit-breaks on a block rather than
retrying into it. Untrusted property/deal text is fenced by default in agent mode.

Conforms to the [Agent CLI Guidelines](https://aclig.dev) (Full); verify with `roost schema | jq .conformance`.

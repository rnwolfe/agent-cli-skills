---
name: nook
description: Search Airbnb and check forward availability as clean JSON (read-only, no API key, booking excluded). Bootstraps the nook binary if it isn't installed, then drives it.
---

# nook

If `nook` isn't on `PATH`, install it:

```bash
uvx nook   # or: uv tool install nook
```

Then **let the binary teach you** — it's read-only, needs no auth, and is self-describing, so don't guess:

- `nook agent` — the full embedded usage contract (incl. the legitimacy boundary).
- `nook schema --json` — machine-readable command tree, exit codes, and conformance.
- Examples:
  - `nook search "Lisbon" --checkin 2026-08-01 --checkout 2026-08-05 --guests 2 --json`
  - `nook availability 12345678 --months 3 --json`   # the wedge: per-day available / min-nights / price
  - `nook listing get 12345678 --json`

Reads public, logged-out Airbnb data at personal scale; **no booking, no login, no evasion** — it
self-throttles and circuit-breaks on a block (exit 7) rather than retrying into it. Untrusted
listing/review text is fenced by default in agent mode.

Conforms to the [Agent CLI Guidelines](https://aclig.dev) (Full); verify with `nook schema | jq .conformance`.

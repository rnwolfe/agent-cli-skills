---
name: ufi
description: Drive Ubiquiti UniFi Network for an agent over the official local API — list/inspect devices, clients, WiFi, firewall, DNS, and run gated mutations. Bootstraps the ufi binary if it isn't installed, then defers to it. Read-only by default; mutations require --allow-mutations.
---

# ufi

If `ufi` isn't on `PATH`, install it:

```bash
brew install rnwolfe/tap/ufi          # macOS / Linux
# or: go install github.com/rnwolfe/ufi/cmd/ufi@latest
# or: curl -fsSL https://uficli.sh/install.sh | sh
```

Point it at the console (API key from **Settings → Control Plane → Integrations → Create API Key**):

```bash
export UNIFI_HOST=https://192.168.1.1
export UNIFI_API_KEY=…      # or: printf %s "$KEY" | ufi auth login   (stored in the OS keyring)
# self-signed console cert? add --insecure
```

Then **let the binary teach you** — it's read-only by default and self-describing, so don't guess:

- `ufi agent` — the full embedded usage contract.
- `ufi schema --json` — machine-readable command tree, exit codes, conformance, and live safety state.
- `ufi doctor --json` — host / key / connectivity / perms.
- Reads: `ufi device list --json --select id,name,model,state`, `ufi client list --json`, etc.

Mutations are **gated**: a blocked one returns `{"code":"MUTATION_BLOCKED"}` (exit 12). Pass
`--allow-mutations` (preview with `--dry-run`). High-stakes config (`network`/`firewall`/`dns`/`acl`)
previews a plan + hash, then `ufi apply <hash> --allow-mutations` executes exactly that plan.

Local-only for now; `ufi cloud …` (Site Manager) is deferred. Conforms to the
[Agent CLI Guidelines](https://aclig.dev) (Full); verify with `ufi schema | jq .conformance`.

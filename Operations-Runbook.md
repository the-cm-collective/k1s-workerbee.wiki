# Operations Runbook

Use this page when WorkerBee is already installed and you need to operate,
inspect, restart, or clean up a local environment.

## First Status Commands

```bash
workerbee doctor
workerbee mcp status
workerbee projects
workerbee ingress status
workerbee trust status
```

For machine-readable detail:

```bash
workerbee mcp status --json
workerbee ingress status --json
```

The MCP status output includes the global dashboard URL, dashboard CA download
URL, CA export/trust commands, LAN CA download URL when applicable, DNS listen
information when DNS is enabled, running state, and state root.

## Restart MCP Cleanly

Use restart when changing ingress exposure, domain, bind address, CA port, DNS
mode, DNS bind address, DNS port, DNS answer, or other daemon options:

```bash
workerbee mcp restart
```

After rebuilding WorkerBee packages or the local k1s runtime wheelhouse, stop
the old daemon before reinstalling and refresh sudo before startup:

```bash
workerbee mcp stop
scripts/build_wheelhouse.sh --k1s-root ../k1s --out dist/workerbee-wheelhouse
uv pip install --python .venv -e '.[dev]' --find-links dist/workerbee-wheelhouse --force-reinstall
sudo -v && workerbee mcp start
```

Use this rebuild sequence instead of plain `mcp restart` when the installed code
or runtime wheelhouse changed.

For LAN ingress:

```bash
workerbee mcp restart --ingress-exposure lan
```

For LAN ingress plus WorkerBee DNS:

```bash
workerbee mcp restart --ingress-exposure lan --ingress-dns forwarding
```

## Project Controls

List all known projects:

```bash
workerbee projects
```

Persist start mode:

```bash
workerbee project mode start
```

Stop without purge:

```bash
workerbee stop
```

Reset project workloads and generated artifacts:

```bash
workerbee reset
```

The global dashboard can also start, stop, delete, or inspect projects. Row
actions target only that row. Selected actions require checked projects. All
actions intentionally ignore the current checkbox selection. Delete means stop,
purge project runtime/state, unregister the project from the global dashboard,
and resync Caddy imports.

## Runtime Cleanup

Inspect stale resources:

```bash
workerbee cleanup
```

Execute cleanup:

```bash
workerbee cleanup --execute
```

Remove images too:

```bash
workerbee cleanup --execute --purge-images
```

Avoid deleting runtime resources manually unless the cleanup output identifies a
gap. WorkerBee labels its resources for targeted cleanup.

## CA and Trust Operations

Export the active Caddy CA:

```bash
workerbee ingress ca --output workerbee-ca.crt
```

Download the active Caddy CA from the global dashboard:

```text
https://dashboard.workerbee.localhost:19443/workerbee-ca.crt
https://dashboard.workerbee.localhost:19443/workerbee-ca.sha256
```

The dashboard CA URL is available in loopback and LAN modes. The separate plain
HTTP LAN CA URL is only published when LAN ingress is explicitly enabled, and is
intended for other devices that cannot yet trust WorkerBee HTTPS.

Install host system trust:

```bash
workerbee trust install --target system
```

Install browser NSS trust:

```bash
workerbee trust install --target nss
```

Remove trust:

```bash
workerbee trust uninstall --target system
workerbee trust uninstall --target nss
```

WorkerBee does not install trust automatically. This keeps local HTTPS
development explicit and reversible.

## Logs and Diagnostics

Project app logs:

```bash
workerbee logs api --tail 100
workerbee logs frontend --tail 100
```

Bounded exec:

```bash
workerbee exec api -- sh -c 'id && pwd && env | sort'
```

Global status:

```bash
workerbee global-dashboard
workerbee ingress status --json
```

## MCP Tooling Notes

Agents should prefer MCP tools for runtime behavior:

- `workerbee_v1_session_start`
- `workerbee_v1_projects`
- `workerbee_v1_project_status`
- `workerbee_v1_ingress_status`
- `workerbee_v1_ingress_probe`
- `workerbee_v1_logs`
- `workerbee_v1_exec`
- `workerbee_v1_cleanup`
- `workerbee_v1_trust_status`

Use local shell commands for repo edits and ordinary unit tests. Use WorkerBee
MCP for image builds, manifest staging, deploy, runtime probes, security review,
and dashboard URLs.

## Release Validation Gates

Before publishing a WorkerBee dev-channel release, run the source gates from the
public checkout:

```bash
ruff check .
.venv/bin/python -m pytest
.venv/bin/python scripts/dev/ai_fabric_lab.py validate
.venv/bin/python scripts/dev/ai_fabric_lab.py validate --stage examples/ai-fabric-lab/stage-plumbing
```

Confirm version metadata and the pinned runtime dependency agree:

```bash
python3.11 - <<'PY'
import tomllib
from pathlib import Path

project = tomllib.loads(Path("pyproject.toml").read_text())["project"]
print(project["version"])
print([dep for dep in project["dependencies"] if dep.startswith("k1s-workerbee-runtime")][0])
PY
```

Build release artifacts after the gates pass:

```bash
rm -rf dist/workerbee-wheelhouse dist/workerbee-wheelhouse.tar.gz
scripts/build_wheelhouse.sh --k1s-root ../k1s --out dist/workerbee-wheelhouse
cp scripts/install-workerbee.sh dist/install-workerbee.sh
(cd dist && sha256sum install-workerbee.sh workerbee-wheelhouse.tar.gz > SHA256SUMS)
```

For a dev-channel release, publish the artifacts under the explicit tag and use
the tagged install URL. Keep `/releases/latest/download/` for the stable
channel unless the dev release is intentionally promoted as latest.

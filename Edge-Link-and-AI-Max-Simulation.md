# Edge Link and AI Max Simulation

Use this runbook when a WorkerBee host needs to connect to an existing k1s core
as a short-lived edge site, or when validating the public AI Max / Strix Halo
edge-cell simulation.

## Scope

Public WorkerBee provides local edge-link runtime and simulation support:

- external k1s edge-link start/status/validate/stop;
- MicroK8s lab bootstrap or explicit external-core bootstrap bundle;
- corrected AI Max 4-node cell model: one gateway plus three cell nodes;
- optional 1, 2, 4, or 8 cell fabric metadata on a simulated LAN scope;
- installer, boot evidence, quarantine, autonomy, HA recovery, governance, and
  readiness evidence fixtures for local validation.

Public WorkerBee does not include private Horizon panels, OpenStack tenant
lifecycle controllers, enterprise installer issuance, LUKS-token handling,
partner proof harnesses, or managed observability bridges.

## Prerequisites

Edge-link is an advanced direct-containerd workflow:

```bash
workerbee --runtime containerd --containerd-privilege sudo-helper doctor
workerbee --runtime containerd --containerd-privilege sudo-helper mcp status
```

For source development, rebuild the local runtime wheelhouse before starting:

```bash
scripts/build_wheelhouse.sh --k1s-root ../k1s --out dist/workerbee-wheelhouse
uv pip install --python .venv -e '.[dev]' --find-links dist/workerbee-wheelhouse --force-reinstall
```

Use a short explicit project name such as `wbedge` or `wb014`. Long project
names make generated DNS names and container labels harder to inspect.

## Start From MicroK8s Lab Bootstrap

This path reads core connection details from the local MicroK8s lab stack:

```bash
workerbee --runtime containerd --containerd-privilege sudo-helper \
  --project wbedge \
  edge-link start \
  --k1s-root ../k1s \
  --from-microk8s \
  --release k1s-dev \
  --namespace k1s-dev \
  --site-id workerbee-edge \
  --node-id workerbee-gateway \
  --cell-node-count 3 \
  --fabric-cell-count 1 \
  --lan-scope workerbee-lan \
  --timeout 240
```

The external core must admit the selected site ID. If the core is configured by
Helm, add the site to the controller values before starting the link.

## Start From Explicit Bundle

When bootstrap data comes from another k1s core, pass a bundle instead of
`--from-microk8s`:

```bash
workerbee --runtime containerd --containerd-privilege sudo-helper \
  --project wbedge \
  edge-link start \
  --k1s-root ../k1s \
  --bundle /path/to/external-core-bootstrap.json \
  --site-id workerbee-edge \
  --node-id workerbee-gateway \
  --cell-node-count 3 \
  --fabric-cell-count 1
```

Keep bootstrap tokens out of logs and screenshots.

## Validate

Inspect status:

```bash
workerbee --runtime containerd --project wbedge edge-link status --k1s-root ../k1s
```

Run validation:

```bash
workerbee --runtime containerd --project wbedge edge-link validate --k1s-root ../k1s
```

Validation checks node heartbeat and advertised capabilities. When NVIDIA
tooling is present and `--no-gpu-smoke` is not set, the validation path can run
a real `runtimeClassName: nvidia` smoke.

## AI Max Evidence Fields

With `--cell-node-count 3`, the WorkerBee state should expose an
`edge_cell_contract` block that includes:

```text
profile: ai-max-edge-cell-v1
size: 4
gateway_discovery.mode: lan-local
installer.profile: nixos-ai-max-edge-cell-installer-v1
installer.verification.status: verified
installer.verification.role_scaffold_ready: true
installer.verification.boot_evidence_ready: true
assurance_enforcement.policy: exclude-quarantined-from-placement
autonomy_state.mode: disconnected-capable
readiness_evidence_bundle
```

The gateway is also a compute node. A one-gateway-only edge site should remain
schedulable at reduced capacity, while a full cell adds three cell nodes.

## Multi-Cell Simulation

Use `--fabric-cell-count 2`, `4`, or `8` to validate larger fabric metadata on
the same simulated LAN scope:

```bash
workerbee --runtime containerd --project wbedge edge-link start \
  --k1s-root ../k1s \
  --from-microk8s \
  --release k1s-dev \
  --namespace k1s-dev \
  --site-id workerbee-edge \
  --node-id workerbee-gateway \
  --cell-node-count 3 \
  --fabric-cell-count 4 \
  --lan-scope edge-lab-a
```

The simulation records metadata and evidence contracts. It does not create
private enterprise installer issuance flows or Horizon product surfaces.

## Cleanup

Stop and keep evidence:

```bash
workerbee --runtime containerd --project wbedge edge-link stop --k1s-root ../k1s
```

Stop and purge disposable state:

```bash
workerbee --runtime containerd --project wbedge edge-link stop --k1s-root ../k1s --purge
```

Inspect cleanup before deleting stale runtime resources:

```bash
workerbee --runtime containerd --project wbedge cleanup
```

Run `cleanup --execute` only after confirming the dry-run targets
WorkerBee-owned namespaces, networks, and state paths.

# Release Channels and Artifacts

Use this page before publishing or testing WorkerBee release artifacts.

## Channels

Stable users should install through the GitHub `latest` release redirect:

```bash
curl -fsSL https://github.com/the-cm-collective/k1s-workerbee/releases/latest/download/install-workerbee.sh | sh
```

Pinned stable installs, dev-channel candidates, and pre-release testers should
use an explicit tag. This prevents an install from resolving to a different
latest stable release:

```bash
curl -fsSL https://github.com/the-cm-collective/k1s-workerbee/releases/download/v0.1.6/install-workerbee.sh | sh
```

Use `PYTHON=python3.11` on hosts where `python3` is older than 3.11:

```bash
curl -fsSL https://github.com/the-cm-collective/k1s-workerbee/releases/download/v0.1.6/install-workerbee.sh | PYTHON=python3.11 sh
```

For a dev-channel candidate, replace `v0.1.6` with the candidate tag.

## Expected Artifacts

Each installable release should publish:

```text
install-workerbee.sh
workerbee-wheelhouse.tar.gz
```

When checksums are generated, also publish:

```text
SHA256SUMS
```

The wheelhouse archive contains `k1s-workerbee`, the pinned
`k1s-workerbee-runtime`, and Python wheels required for offline or mostly
offline installation. The installer uses the active virtual environment when
`VIRTUAL_ENV` is set. Without an active venv, it creates a standalone WorkerBee
venv under `${XDG_DATA_HOME:-$HOME/.local/share}/workerbee/venv` and writes a
wrapper to `~/.local/bin/workerbee`.

## Build Artifacts From Source

From a checkout with a sibling `../k1s` runtime source:

```bash
rm -rf dist/workerbee-wheelhouse dist/workerbee-wheelhouse.tar.gz
scripts/build_wheelhouse.sh --k1s-root ../k1s --out dist/workerbee-wheelhouse
cp scripts/install-workerbee.sh dist/install-workerbee.sh
(cd dist && sha256sum install-workerbee.sh workerbee-wheelhouse.tar.gz > SHA256SUMS)
```

Inspect the archive:

```bash
tar -tzf dist/workerbee-wheelhouse.tar.gz | sort | sed -n '1,80p'
```

## Clean Install Smoke

Use a clean temporary virtual environment before publishing:

```bash
tmpdir="$(mktemp -d)"
python3.11 -m venv "$tmpdir/venv"
WORKERBEE_INSTALL_BASE_URL="file://$PWD/dist" "$tmpdir/venv/bin/python" -m pip --version
WORKERBEE_INSTALL_BASE_URL="file://$PWD/dist" VIRTUAL_ENV="$tmpdir/venv" ./dist/install-workerbee.sh
"$tmpdir/venv/bin/workerbee" --version
"$tmpdir/venv/bin/workerbee" doctor
```

For a release downloaded from GitHub, download the artifacts into one directory
and set `WORKERBEE_INSTALL_BASE_URL="file://$(pwd)"` before running the
installer. Verify `workerbee --version` matches the release tag.

## Promotion Notes

- Keep `/releases/latest/download/` for stable installs unless the release is
  intentionally promoted as latest.
- Use `/releases/download/<tag>/` for pre-release and dev-channel validation.
- Do not publish private SaaS/Horizon artifacts in public WorkerBee releases.
- Re-run [[Operations Runbook|Operations-Runbook]] release validation gates
  after any version, runtime pin, or packaging script change.

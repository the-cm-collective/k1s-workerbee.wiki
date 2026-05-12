# Troubleshooting

Start every investigation with status:

```bash
workerbee doctor
workerbee mcp status
workerbee ingress status
workerbee projects
```

Use `--json` when sharing logs or debugging with an agent:

```bash
workerbee mcp status --json
workerbee ingress status --json
```

## MCP Is Not Running

Start or restart:

```bash
workerbee mcp start
workerbee mcp restart
```

If the port is busy:

```bash
ss -lntup | grep ':8765'
```

Change the MCP port:

```bash
workerbee mcp restart --port 8876
```

## Dashboard Certificate Is Not Trusted

Export the CA:

```bash
workerbee ingress ca --output workerbee-ca.crt
```

Install system trust:

```bash
workerbee trust install --target system
```

Install browser NSS trust:

```bash
workerbee trust install --target nss
```

Check trust status:

```bash
workerbee trust status
```

On NixOS, system trust is declarative. Add the exported certificate to
`security.pki.certificates` and rebuild, or use NSS trust for browser-only
testing.

## CA Export Fails

The CA exists after WorkerBee Caddy has started and exported its local root:

```bash
workerbee mcp restart
workerbee mcp status
workerbee ingress ca --output workerbee-ca.crt
```

If it still fails, inspect:

```bash
workerbee ingress status --json
```

Look for `ca_ready`, `ca_bundle`, `probe_error`, and runtime probe details.

## LAN Device Cannot Resolve WorkerBee Names

Check WorkerBee DNS:

```bash
workerbee mcp status
workerbee ingress status --json
```

Confirm the client device DNS server is set to the WorkerBee host LAN IP. If
using a custom DNS port, verify the client supports custom DNS ports.

If DNS port `53` is busy on the WorkerBee host:

```bash
sudo ss -lntup | grep ':53'
```

Either free the port for the test window, bind WorkerBee DNS to a specific LAN
IP, or use a custom port for clients that support it.

## LAN Device Resolves but HTTPS Fails

Check:

- The LAN device installed the WorkerBee CA.
- The hostname uses the active base domain from `workerbee mcp status`.
- Host firewall allows `19443/tcp`.
- Runtime port publishing is active.
- The project stack is running.

Commands:

```bash
workerbee projects
workerbee ingress status
workerbee mcp status
```

## Project Is Stopped

If status reports `PROJECT_STOPPED`, change mode:

```bash
workerbee project mode lazy
workerbee project mode start
```

Then start or deploy again.

## Runtime Resources Are Stale

Inspect first:

```bash
workerbee cleanup
```

Execute cleanup:

```bash
workerbee cleanup --execute
```

If images are stale too:

```bash
workerbee cleanup --execute --purge-images
```

## Direct Containerd Fails

Check privilege state:

```bash
workerbee --runtime containerd containerd-privilege status
```

Try the helper strategy:

```bash
workerbee --runtime containerd --containerd-privilege sudo-helper profile list
```

Stop the helper after the session:

```bash
workerbee --runtime containerd containerd-privilege stop-helper
```

If direct containerd is not required for the task, switch back to Podman or
Docker for normal app validation.

# LAN Ingress, DNS, and CA

WorkerBee defaults to loopback-only ingress. LAN ingress is an explicit local
development mode for testing WorkerBee apps from another device on the same
trusted network.

## Enable LAN Ingress

```bash
workerbee mcp restart --ingress-exposure lan
workerbee mcp status
```

In LAN mode, WorkerBee Caddy binds to `0.0.0.0`. If no ingress domain is
provided, WorkerBee derives an `sslip.io` base domain from the host LAN IP, for
example:

```text
192-168-1-23.sslip.io
```

Project URLs then look like:

```text
https://app.<project>.192-168-1-23.sslip.io:19443/
```

Use an explicit domain when you want stable names:

```bash
workerbee mcp restart \
  --ingress-exposure lan \
  --ingress-domain workerbee.home.arpa
```

## Enable WorkerBee DNS

WorkerBee can run a small forwarding DNS server for local devices. It answers
the WorkerBee base domain and subdomains with the WorkerBee host LAN IP, and
forwards other DNS names to the configured upstream resolvers.

```bash
workerbee mcp restart \
  --ingress-exposure lan \
  --ingress-dns forwarding
```

With DNS forwarding enabled and no explicit domain, WorkerBee defaults to:

```text
workerbee.home.arpa
```

Project URLs then look like:

```text
https://app.<project>.workerbee.home.arpa:19443/
```

## Client Device Setup

On the phone, tablet, or laptop being used as the LAN client:

1. Set DNS server to the WorkerBee host LAN IP.
2. Install or trust the WorkerBee CA.
3. Open the project URL printed by `workerbee projects` or the global dashboard.

Most real devices require DNS port `53`. Some operating systems and browsers do
not support a custom DNS server port in normal network settings. If your client
does support a custom port, start WorkerBee DNS on one:

```bash
workerbee mcp restart \
  --ingress-exposure lan \
  --ingress-dns forwarding \
  --ingress-dns-port 1053
```

Bind to a specific host interface when needed:

```bash
workerbee mcp restart \
  --ingress-exposure lan \
  --ingress-dns forwarding \
  --ingress-dns-bind 192.168.1.23 \
  --ingress-dns-answer 192.168.1.23
```

## CA Downloads

The CA certificate is public certificate material. The global dashboard exposes
the active CA over the dashboard HTTPS host in every ingress mode:

```text
https://dashboard.workerbee.localhost:19443/workerbee-ca.crt
https://dashboard.workerbee.localhost:19443/workerbee-ca.sha256
```

In explicit LAN mode, WorkerBee also exposes a plain HTTP CA download endpoint
for other devices that cannot yet trust WorkerBee HTTPS.

With DNS enabled, the default URL is:

```text
http://ca.workerbee.home.arpa:19080/workerbee-ca.crt
```

Without WorkerBee DNS, the URL uses the selected LAN domain, for example:

```text
http://ca.192-168-1-23.sslip.io:19080/workerbee-ca.crt
```

From the WorkerBee host, export the CA:

```bash
workerbee ingress ca --output workerbee-ca.crt
```

From another LAN machine with shell access:

```bash
curl -fsSL http://ca.workerbee.home.arpa:19080/workerbee-ca.crt -o workerbee-ca.crt
```

`workerbee mcp status`, `workerbee ingress status`, and
`workerbee_v1_ingress_status` print or return the exact CA export, trust, and
download fields for the active mode. The `ca_download_url` field is the LAN
HTTP URL when LAN mode is enabled. The dashboard CA fields point at the global
dashboard host.

## Host Firewall

LAN mode needs the selected ports reachable from the client device:

- HTTPS ingress: default `19443/tcp`.
- CA download: default `19080/tcp`, LAN mode only.
- DNS forwarding: default `53/udp` and usually `53/tcp` depending on client.

If a client cannot connect, check host firewall rules, container runtime port
publishing, and whether another local service owns the DNS port.

## Security Boundaries

Use LAN mode only on a trusted development network. WorkerBee still keeps MCP
loopback-only unless you explicitly opt into remote MCP binding. LAN ingress
exposes app HTTP(S) surfaces and the CA download endpoint, not the MCP control
plane by default.

Do not install the WorkerBee CA on devices you do not control. Remove trust when
the test window is complete if the device is not dedicated to development.

# Troubleshooting

Symptom, cause, fix. These were observed on real servers. For anything not listed, see the [operations reference](https://github.com/AveGamers/edge-protection/blob/main/docs/operations.md) and [[Home]] for how to report it.

## Install and update

### Installer says "no release found" or the latest lookup fails
- Cause: usually the GitHub API rate limit. The plain one-liner works without `EDGE_VERSION` and falls back to the newest release while no stable one exists.
- Fix: wait and retry, or pin a tag: `sudo EDGE_VERSION=<tag> bash install.sh`

### Installer waits a long time at the package step on a new VPS
- Cause: unattended-upgrades holds the dpkg lock after first boot.
- Fix: none needed. The installer waits up to 10 minutes and retries. Let it run.

### "not running: prometheus-alertmanager" right after install
- Seen on builds older than v0.2.0-rc2.
- Cause: the Debian package starts alertmanager before the override is in place. It crash-loops into systemd's start limit.
- Fix: fixed in v0.2.0-rc2. Manually: `systemctl reset-failed prometheus-alertmanager && systemctl restart prometheus-alertmanager`

### Signed out unexpectedly
- Sessions survive updates and planned restarts. After an edged crash everyone signs in again. See [sessions](https://github.com/AveGamers/edge-protection/blob/main/docs/security-model.md#sessions).

### `edge-update` does nothing or refuses
- Without a version it never downgrades: if you run a newer build than the latest release, it does nothing. Name a version to go back.
- A release may require a minimum version. The message names the intermediate update, for example "Update to X first". See [Update order](https://github.com/AveGamers/edge-protection/blob/main/docs/operations.md#update-order).
- Only one update runs at a time. Follow it with `journalctl -u edge-update`.

### Update rolled back
- The health check covers `edged`, its `/api/health`, and `gate` and `edge-sentry` when they ran before the update. A failure rolls back automatically.
- Fix: read `journalctl -u edge-update` and the failing unit's log, then retry.

## Dashboard and firewall

### Browser certificate warning on https://<IP>
- Expected until a domain is set. The dashboard uses an internal certificate. Set a domain under Settings, Domain & certificates.

### A firewall change reverted after 5 minutes
- Cause: unconfirmed firewall applies roll back automatically.
- Fix: confirm in the dashboard (banner on every page), or `POST /api/services/firewall/confirm` with the `id` from the apply reply. See [commit/confirm](https://github.com/AveGamers/edge-protection/blob/main/docs/operations.md#firewall-apply-commitconfirm).

## Java players

### Players cannot connect; backend log shows PROXY header errors or connection reset
- Cause: the endpoint's `proxyProtocol` and the backend setting do not match.
- Fix: enable both or neither. On Paper: `proxies.proxy-protocol: true` in `config/paper-global.yml`. See [Java service](https://github.com/AveGamers/edge-protection/blob/main/docs/deploy-guide.md#java-service).

### Connecting by bare IP or an unknown hostname is rejected
- By design. Add the hostname (or the IP) to the service's `hostnames`.

## Bedrock and Geyser

### Players time out although the edge forwards the traffic
- Cause: a UDP server on the backend listens on `0.0.0.0` (for example Geyser's `bedrock.address`). Replies leave through the backend's normal route instead of the tunnel.
- Fix, either: bind the server to the backend's tunnel address (for example `10.66.0.2`), or list its UDP port in the tunnel form under "UDP ports of servers that listen on 0.0.0.0" (API: `udpPorts`). The second works for the stock Bedrock Dedicated Server. That port is then not reachable directly on the backend.
- Check on the backend: `tcpdump -ni <wg interface> udp port 19132`. In this failure, requests arrive with the real client IP but no replies go out on the tunnel.
- Details: [Bedrock / Geyser](https://github.com/AveGamers/edge-protection/blob/main/docs/deploy-guide.md#bedrock--geyser), [Connect a backend](https://github.com/AveGamers/edge-protection/blob/main/docs/operations.md#connect-a-backend-wireguard-tunnel).

### `bedrock-probe.py --kind ping` gets no reply although Geyser runs
- Cause: Geyser 2.12 defaults to `transport: nethernet`, which answers no RakNet ping.
- Expected. Use transport `both` to test RakNet. See [Verify](https://github.com/AveGamers/edge-protection/blob/main/docs/deploy-guide.md#verify).

### Geyser advertises the wrong address or leaks the origin
- Fix: set `signaling.advertise-addresses` to the edge's address or hostname and `signaling.stun-discovery: false`. With STUN discovery on, Geyser advertises the backend's own address. Re-check both after every Geyser upgrade. NetherNet is the default transport. See [Geyser behind the edge](https://github.com/AveGamers/edge-protection/blob/main/docs/operations.md#geyser-behind-the-edge).

## WireGuard

### Tunnel is down for about 2 minutes after the edge reboots
- Normal handshake and rekey timing (observed). The generated config uses PersistentKeepalive 25. Wait; no action needed.

### IPv6 players cannot reach a forwarded service
- Add the tunnel's optional IPv6 address and the backend's IPv6 tunnel address as a second backend of the service. edged then enables IPv6 forwarding itself (with `accept_ra = 2` on the WAN). See [Connect a backend](https://github.com/AveGamers/edge-protection/blob/main/docs/operations.md#connect-a-backend-wireguard-tunnel).

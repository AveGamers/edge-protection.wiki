# Troubleshooting

Symptom, cause, fix. These were observed on real servers. For anything not listed, see the [operations reference](https://github.com/AveGamers/edge-protection/blob/main/docs/operations.md) and [[Home]] for how to report it.

## Install and update

### Installer says "no release found" or the latest lookup fails
- Cause: only pre-releases exist, or the GitHub API rate limit is hit.
- Fix: name the tag. `sudo EDGE_VERSION=v0.2.0-rc3 bash install.sh`

### Installer waits a long time at the package step on a new VPS
- Cause: unattended-upgrades holds the dpkg lock after first boot.
- Fix: none needed. The installer waits up to 10 minutes and retries. Let it run.

### "not running: prometheus-alertmanager" right after install
- Seen on builds older than v0.2.0-rc2.
- Cause: the Debian package starts alertmanager before the override is in place. It crash-loops into systemd's start limit.
- Fix: fixed in v0.2.0-rc2. Manually: `systemctl reset-failed prometheus-alertmanager && systemctl restart prometheus-alertmanager`

### Signed out after an update
- Expected. Sessions are kept in memory, so an update or any edged restart signs everyone out.

### Update reported success, but players cannot connect
- Cause: the update health check covers only `edged` and its `/api/health`. It does not cover `gate` or `edge-sentry`.
- Fix: run `systemctl is-active gate edge-sentry`, then check `journalctl -u gate -u edge-sentry`.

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
- Cause: Geyser's `bedrock.address` is `0.0.0.0`. UDP replies leave through the backend's normal route instead of the tunnel.
- Fix: set it to the backend's tunnel address, for example `10.66.0.2`.
- Check on the backend: `tcpdump -ni <wg interface> udp port 19132`. In this failure, requests arrive with the real client IP but no replies go out on the tunnel.
- Details: [Bedrock / Geyser](https://github.com/AveGamers/edge-protection/blob/main/docs/deploy-guide.md#bedrock--geyser).

### `bedrock-probe.py --kind ping` gets no reply although Geyser runs
- Cause: Geyser 2.12 defaults to `transport: nethernet`, which answers no RakNet ping.
- Expected. Use transport `both` to test RakNet. See [Verify](https://github.com/AveGamers/edge-protection/blob/main/docs/deploy-guide.md#verify).

### Geyser advertises the wrong address
- Fix: set `signaling.advertise-addresses` to the edge's address or hostname. See [Geyser behind the edge](https://github.com/AveGamers/edge-protection/blob/main/docs/operations.md#geyser-behind-the-edge).

## WireGuard

### Tunnel is down for about 2 minutes after the edge reboots
- Normal handshake and rekey timing (observed). The generated config uses PersistentKeepalive 25. Wait; no action needed.

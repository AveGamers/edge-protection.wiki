# FAQ

**Dedicated edge or on the game server?**
Use a dedicated edge. The edge filters traffic and the backend should stay out of its path. See [What you need](https://github.com/AveGamers/edge-protection/blob/main/docs/deploy-guide.md#what-you-need).

**Does the backend see real player IPs?**
Yes. Java: through the PROXY protocol (enable it on the endpoint and on the backend). Bedrock and other UDP: DNAT through the tunnel keeps the client address. See [Forwarded services](https://github.com/AveGamers/edge-protection/blob/main/docs/operations.md#forwarded-services).

**Can I run without WireGuard?**
Yes. WireGuard is the default, not mandatory. An endpoint can use the `direct` transport. The backend must then accept traffic from any source on that port and send replies back through the edge. See [Direct transport](https://github.com/AveGamers/edge-protection/blob/main/docs/operations.md#forwarded-services).

**Which OS?**
Debian 13/12 or Ubuntu, x86_64, systemd. For XDP the kernel must expose BTF (`/sys/kernel/btf/vmlinux`). See [README](https://github.com/AveGamers/edge-protection/blob/main/README.md#installation).

**How do I update?**
`sudo edge-update` (or `sudo edge-update <version>`; while only pre-releases exist, name the tag). It rolls back if its health check fails. Then run `systemctl is-active gate edge-sentry`. See [Updates and rollback](https://github.com/AveGamers/edge-protection/blob/main/docs/deploy-guide.md#updates-and-rollback).

**How do I uninstall?**
`sudo edge-uninstall`.

**Where is Grafana?**
At `/grafana` under the dashboard address or domain. It needs the observability stack (`EDGE_ENABLE_OBSERVABILITY`).

**Where do I report a bug or a security issue?**
See [[Home]].

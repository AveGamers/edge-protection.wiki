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
Admins see "Update available" in the dashboard (checked every 6 hours) and update with one click after confirmation under Settings, System. Or run `sudo edge-update`. It never downgrades without an explicit version, and a release may require a minimum version first. Health checks cover edged, gate and edge-sentry and roll back on failure. Sessions survive. See [Update order](https://github.com/AveGamers/edge-protection/blob/main/docs/operations.md#update-order) and [Updates and rollback](https://github.com/AveGamers/edge-protection/blob/main/docs/deploy-guide.md#updates-and-rollback).

**Are there backups?**
Yes. Daily self-backups go to `/var/backups/edge-protection`, including the dashboard state. Retention is `EDGE_BACKUP_KEEP` in `/etc/edge-protection/backup.conf` (default 30). Restore steps: [Self-backups](https://github.com/AveGamers/edge-protection/blob/main/docs/operations.md#self-backups).

**Can I change the dashboard name and logo?**
Yes, under Settings, Appearance. See [Appearance](https://github.com/AveGamers/edge-protection/blob/main/docs/operations.md#appearance).

**Does it support IPv6?**
Yes. Tunnels take an optional IPv6 address and forwarded services can have an IPv6 backend. See [Connect a backend](https://github.com/AveGamers/edge-protection/blob/main/docs/operations.md#connect-a-backend-wireguard-tunnel).

**How do I uninstall?**
`sudo edge-uninstall`.

**Where is Grafana?**
At `/grafana` under the dashboard address or domain. It needs the observability stack (`EDGE_ENABLE_OBSERVABILITY`).

**Where do I report a bug or a security issue?**
See [[Home]].

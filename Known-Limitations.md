# Known limitations

Full lists: [deploy guide](https://github.com/AveGamers/edge-protection/blob/main/docs/deploy-guide.md#known-limitations) and [accepted residual risks](https://github.com/AveGamers/edge-protection/blob/main/docs/operations.md#accepted-residual-risks).

- **IPv4 tunnel addresses only.** See [Connect a backend](https://github.com/AveGamers/edge-protection/blob/main/docs/operations.md#connect-a-backend-wireguard-tunnel).
- **One backend connects to one edge** this way (fixed routing table 51820 on the backend).
- **IPv6 forwarding is off by default.** IPv6 backends of DNAT-forwarded services need manual setup. See [Installer and kernel settings](https://github.com/AveGamers/edge-protection/blob/main/docs/operations.md#installer-and-kernel-settings).
- **Stock Bedrock Dedicated Server is not supported through the tunnel.** It cannot bind to one address. Put Geyser in front, or reach it directly.
- **Sessions are kept in memory.** An edged restart or update signs everyone out. See [sessions](https://github.com/AveGamers/edge-protection/blob/main/docs/security-model.md#sessions).
- **The update health check misses gate and edge-sentry.** After an update run `systemctl is-active gate edge-sentry`.
- **monitoring-setup continues when the package-list refresh fails.** The observability install does not abort. Check that Prometheus, Alertmanager and Grafana are running.
- **DNAT matches the WAN interface and port**, not a specific listen address.

Tracked as GitHub issues: see the [issue list](https://github.com/AveGamers/edge-protection/issues). Report new ones via [[Home]].

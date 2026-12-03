# Known limitations

Full lists: [deploy guide](https://github.com/AveGamers/edge-protection/blob/main/docs/deploy-guide.md#known-limitations) and [accepted residual risks](https://github.com/AveGamers/edge-protection/blob/main/docs/operations.md#accepted-residual-risks).

- **One backend connects to one edge** through a tunnel (fixed routing table 51820 on the backend).
- **A UDP server on `0.0.0.0`** (for example the Bedrock Dedicated Server) needs its port listed under the tunnel's UDP ports. It is then not reachable directly on the backend.
- **IPv6 backends** need the tunnel's optional IPv6 address and a second (IPv6) backend in the service.
- **DNAT matches the WAN interface and port**, not a specific listen address.
- **Sessions do not survive an edged crash.** Updates and planned restarts keep them.
- **After an update rollback**, `update.sh` checks health, not the running release version. A rollback to a release from before saved protection levels leaves XDP in dry-run; re-enable enforcement by hand.
- **Backups stay on the node.** Copy them off regularly, see [Self-backups](https://github.com/AveGamers/edge-protection/blob/main/docs/operations.md#self-backups).

Issues are tracked on GitHub: see the [issue list](https://github.com/AveGamers/edge-protection/issues). Report new ones via [[Home]].

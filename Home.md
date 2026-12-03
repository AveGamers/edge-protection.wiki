# edge-protection

edge-protection is a Layer-7 DDoS protection edge for game and web applications.
It filters traffic with XDP, nftables and an L7 sentry, and forwards only the clean remainder to your servers.
The first target is Minecraft (Java and Bedrock). It is open source (AGPL-3.0).

This wiki is a navigation and troubleshooting layer. The documentation in the repository is the source of truth.

## Start here

- [Deploy guide](https://github.com/AveGamers/edge-protection/blob/main/docs/deploy-guide.md): put the edge in front of a Minecraft server. Follow it top to bottom.
- [Operations reference](https://github.com/AveGamers/edge-protection/blob/main/docs/operations.md): firewall commit/confirm, recovery, services, tunnels, residual risks.
- [AGENTS.md](https://github.com/AveGamers/edge-protection/blob/main/AGENTS.md): entry point for AI agents, safety rules, API flow.
- [Security model](https://github.com/AveGamers/edge-protection/blob/main/docs/security-model.md): roles, sessions, login throttling, OIDC.
- [[Troubleshooting]], [[Known-Limitations]], [[FAQ]]

## Current release

v0.2.0-rc4 is a pre-release. GitHub's "latest" lookup ignores pre-releases, so name the tag:

```bash
curl -fsSLo install.sh https://raw.githubusercontent.com/AveGamers/edge-protection/main/install.sh
sudo EDGE_VERSION=v0.2.0-rc4 bash install.sh
```

## Reporting problems

- Bugs, unclear docs, feature requests: [open an issue](https://github.com/AveGamers/edge-protection/issues/new/choose) and pick a template. One problem per issue.
- Include the version (`edgectl version`), OS, steps, and relevant `journalctl -u <unit>` lines.
- Never post passwords, WireGuard keys, session cookies or tokens. Redact player IPs.
- Security issues: use the [private advisory form](https://github.com/AveGamers/edge-protection/security/advisories/new). Never a public issue.

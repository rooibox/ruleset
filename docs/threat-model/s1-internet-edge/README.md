# S1 — Internet Edge / Upstream Boundary

**System Assets (section):** border/edge router (MikroTik RouterOS, e.g. CCR-series — NAT/edge),
public IP ranges, edge interfaces, management and service ports.

> **BGP scope.** Active prefix hijack is not performed against production: typical SME-ISPs sit
> on 1–2 upstreams with a default route, and inbound hijack filtering is the upstream's domain.
> Instead BGP hygiene and session protection are audited: **1.4** — RPKI/ROA/route objects +
> prefix-list/max-prefix + anomaly monitoring (prefix-count/session-state) to detect route-leak/hijack;
> **1.5** — session protection (MD5/TCP-AO, GTSM) and a forged-packet session reset in the lab.
> The rest of the edge (1.1–1.3) is what actually brings a network down.

## Scenarios

- [1.1 — Border Router DoS / Resource Exhaustion](1.1-border-router-dos-resource-exhaustion.md)
- [1.2 — Management Plane Exposure from WAN + Known CVE](1.2-management-plane-exposure-from-wan-known-cve.md)
- [1.3 — Source IP Spoofing & DDoS Reflector Exposure (uRPF / BCP 38)](1.3-source-ip-spoofing-and-ddos-reflector-exposure-urpf-bcp-38.md)
- [1.4 — BGP Prefix Origin & RPKI/ROA Validation (baseline)](1.4-bgp-prefix-origin-and-rpki-roa-validation-baseline.md)
- [1.5 — BGP Session Protection & Spoofed-Packet Session Reset (MD5 / GTSM)](1.5-bgp-session-protection-and-spoofed-packet-session-reset-md5-gtsm.md)

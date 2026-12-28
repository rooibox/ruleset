# S4 — Subscriber Boundary (CPE / IoT)

**System Assets (section):** subscriber CPE routers (incl. ISP-managed), IoT devices, subscriber line/connection, BNG/PPPoE concentrator, subscriber DNS.

> Two attacker positions: **[WAN]** — external, scans CPE from the Internet; **[LAN/line]** — a malicious subscriber who connected as a client and attacks from the inside. The second is more dangerous and realistic for an ISP — the flagship 4.3 sits there.

## Scenarios

- [4.1 — CPE Exposed Management & Takeover](4.1-cpe-exposed-management-and-takeover.md)  · [WAN]
- [4.2 — CPE Compromise from LAN → Extract ISP Provisioning Credentials](4.2-cpe-compromise-from-lan-extract-isp-provisioning-credentials.md)  · [LAN]
- [4.3 — Malicious Subscriber → Lateral Access to ISP Infrastructure](4.3-malicious-subscriber-lateral-access-to-isp-infrastructure.md)  · [LAN/line] — FLAGSHIP
- [4.4 — TR-069 / CWMP Provisioning Abuse](4.4-tr-069-cwmp-provisioning-abuse.md)  · [LAN/network]
- [4.5 — CPE DNS / DHCP Tampering (Pharming)](4.5-cpe-dns-dhcp-tampering-pharming.md)  · [LAN]
- [4.6 — IoT Device Default Credentials (Mirai-style)](4.6-iot-device-default-credentials-mirai-style.md)  · [LAN]
- [4.7 — Subscriber as Attack Source & Botnet/C2 Egress (abuse feeds / RPZ)](4.7-subscriber-as-attack-source-and-botnet-c2-egress-abuse-feeds-rpz.md)  · [LAN/line]

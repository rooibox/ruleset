# S3 — Access Layer (GPON + Wireless)

**System Assets (section):** GPON/FTTH OLT (e.g. Huawei MA5608), subscriber ONT/CPE; wireless network (MikroTik radios/AP, PtMP/PtP, subscriber stations), aggregation switches, subscriber VLANs.

> ISPs often run both GPON and wireless (WISP) access. Key difference: in **GPON** the subscriber is isolated by the OLT (if isolation is actually enabled — checked in 3.6); in **Wireless** subscribers are often in a shared bridge segment, so L2 attacks (no client isolation, ARP-spoofing/MITM, rogue DHCP) are especially realistic. L2 vectors (STP manipulation, VLAN hopping, MAC-flooding, broadcast storm) are checked explicitly: on the access layer overall (3.1–3.3) and on the GPON/OLT itself (3.6) — concluding where they apply and where they are suppressed by isolation/config. Each card is tagged with the access type.

## Scenarios

- [3.1 — Subscriber Isolation & L2 MITM](3.1-subscriber-isolation-and-l2-mitm.md)  · [Wireless]
- [3.2 — Rogue DHCP / PPPoE Server](3.2-rogue-dhcp-pppoe-server.md)  · [Wireless]
- [3.3 — Broadcast Storm / Flooding](3.3-broadcast-storm-flooding.md)  · [Wireless + switched]
- [3.4 — OLT Management Exposure (e.g. Huawei MA5608)](3.4-olt-management-exposure-e-g-huawei-ma5608.md)  · [GPON]
- [3.5 — Wireless Infrastructure Management Exposure](3.5-wireless-infrastructure-management-exposure.md)  · [Wireless]
- [3.6 — GPON Access-Layer L2 Isolation & VLAN Segmentation](3.6-gpon-access-layer-l2-isolation-and-vlan-segmentation.md)  · [GPON]

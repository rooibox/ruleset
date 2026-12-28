# Rooibox — ISP Network Threat Model

A vendor-representative reference set of penetration-testing scenarios for ISP / WISP
networks, used as the basis for building open-source threat descriptions and detection
content. **35 scenarios** across **5 perimeter boundaries**:

- [S1 — Internet Edge / Upstream](s1-internet-edge/) (1.1–1.5)
- [S2 — Core / Distribution](s2-core-distribution/) (2.1–2.5)
- [S3 — Access Layer: GPON + Wireless](s3-access-layer/) (3.1–3.6)
- [S4 — Subscriber Boundary: CPE / IoT](s4-subscriber-boundary/) (4.1–4.7)
- [S5 — Server Infrastructure: AAA / Web / DNS / Monitoring](s5-server-infrastructure/) (5.1–5.12)

**Web applications** (ACS, billing, customer portal, NMS, network documentation / IPAM)
share one methodology: the [Web-App Test Profile](webapp-profile.md) — WA-0 version →
WA-3 access control ("rogue admin") → WA-5 CVE — with per-app parameters in
[webapps/](webapps/).

**Tooling (representative, open-source):** nmap/masscan, nuclei, Hexstrike-AI (agentic
scanning on Kali + MCP), hping3/Scapy, Hydra, Burp/sqlmap, tcpdump. Findings can be
aggregated into a SIEM/XDR (e.g. Wazuh) for monitoring and correlation.

**Scenario type (per card):** `[Whitebox] [Blackbox] [Greybox] [Agentic]`.
**Technique mapping:** MITRE ATT&CK (Enterprise).

> Product and model names (MikroTik RouterOS, Huawei MA5608, FreeRADIUS, PowerDNS/Knot,
> NGINX, GenieACS, Zabbix, …) appear only as **representative examples** of the classes
> of equipment commonly deployed by ISPs. No specific operator, network or inventory is
> implied.

---

## How to read a scenario card

> **Attacker position:** `[External]` — outside the network (Internet/WAN);
> `[Internal]` — already inside (service/management segment, insider or compromised host);
> `[Subscriber]` — from the customer side (line/CPE/LAN). Many scenarios have several positions.

> **Asset framing.** Each section lists representative **System Assets** (equipment/services)
> and per-scenario **Data Assets** (valuable data). These describe the classes of assets a
> scenario touches, not any real inventory.

Each card follows the same shape: Description → Type → Position → Data Assets →
Security Mechanisms → Assumptions → What we audit → How to reproduce (lab) → Pass/fail →
Phases (ATT&CK-mapped: Info Gathering / Vuln Assessment / Exploitation).

## Scope note

This document is the **single source of truth** for the threat model. It defines attack
scenarios for lab reproduction (threat vectors, assets, tools, replication steps). It does
not itself specify detection logic — SIEM rules and time-to-detect metrics are a separate
concern, tracked in [coverage.md](coverage.md), which maps each scenario to the Wazuh
rule(s) (or other control) that detect or mitigate it. Other parts of this organization
(`ruleset`, threat-feeds, dns-engine) should reference scenario IDs from here rather than
duplicating scenario text.

## Sections at a glance

| Section | Boundary | Scenarios | Flagship |
|---|---|---|---|
| [S1](s1-internet-edge/) | Internet Edge / Upstream | 1.1–1.5 | 1.2 Management Plane Exposure from WAN |
| [S2](s2-core-distribution/) | Core / Distribution (RouterOS) | 2.1–2.5 | 2.1 Winbox Unauth Credential Disclosure (CVE-2018-14847) |
| [S3](s3-access-layer/) | Access Layer (GPON + Wireless) | 3.1–3.6 | 3.6 GPON L2 Isolation & VLAN Segmentation |
| [S4](s4-subscriber-boundary/) | Subscriber Boundary (CPE / IoT) | 4.1–4.7 | 4.3 Malicious Subscriber → Lateral Access to ISP Infrastructure |
| [S5](s5-server-infrastructure/) | Server Infrastructure (AAA/Web/DNS/Monitoring) | 5.1–5.12 | 5.1 RADIUS Shared Secret & Blast-RADIUS |

---

*Attack-scenario definitions for lab reproduction (threat vectors, assets, tools, replication
steps). Detection logic (SIEM rules, time-to-detect metrics) is a separate integration/
validation concern; where a SIEM (e.g. Wazuh) is referenced it is only as a monitoring/
aggregation tool for surfacing results.*

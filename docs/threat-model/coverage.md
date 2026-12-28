# Threat-Model Coverage Matrix

Maps each threat-model scenario to the Wazuh rule(s) (or other detective/preventive
control) that cover it. Scenario text lives only in the per-section files in this
directory ([S1](s1-internet-edge/)–[S5](s5-server-infrastructure/)); this file is
the link between "what we test" and "what fires."

Status values: `✅ covered` · `🟡 partial` · `⛔ not covered` · `n/a` (passive/audit-only
scenario, no detection rule expected).

## S1 — Internet Edge / Upstream

| Scenario | Title | Wazuh rule id(s) | Status | Notes |
|---|---|---|---|---|
| 1.1 | Border Router DoS / Resource Exhaustion | | ⛔ | |
| 1.2 | Management Plane Exposure from WAN + Known CVE | | ⛔ | |
| 1.3 | Source IP Spoofing & DDoS Reflector Exposure | | ⛔ | |
| 1.4 | BGP Prefix Origin & RPKI/ROA Validation | | n/a | passive audit, not an alert |
| 1.5 | BGP Session Protection & Spoofed-Packet Session Reset | | ⛔ | |

## S2 — Core / Distribution

| Scenario | Title | Wazuh rule id(s) | Status | Notes |
|---|---|---|---|---|
| 2.1 | RouterOS CVE-2018-14847 (Winbox Unauth Credential Disclosure) | | ⛔ | |
| 2.2 | Outdated RouterOS → Known CVE Chain (incl. CVE-2023-30799) | | ⛔ | |
| 2.3 | Default / Weak Credentials & Brute Force | | ⛔ | |
| 2.4 | Exposed Services & Management on Core/Distribution | | ⛔ | |
| 2.5 | RouterOS DNS Cache Abuse (Open Resolver + Cache Poisoning) | | ⛔ | |

## S3 — Access Layer (GPON + Wireless)

| Scenario | Title | Wazuh rule id(s) | Status | Notes |
|---|---|---|---|---|
| 3.1 | Subscriber Isolation & L2 MITM | | ⛔ | |
| 3.2 | Rogue DHCP / PPPoE Server | | ⛔ | |
| 3.3 | Broadcast Storm / Flooding | | ⛔ | |
| 3.4 | OLT Management Exposure | | ⛔ | |
| 3.5 | Wireless Infrastructure Management Exposure | | ⛔ | |
| 3.6 | GPON Access-Layer L2 Isolation & VLAN Segmentation | | ⛔ | |

## S4 — Subscriber Boundary (CPE / IoT)

| Scenario | Title | Wazuh rule id(s) | Status | Notes |
|---|---|---|---|---|
| 4.1 | CPE Exposed Management & Takeover | | ⛔ | |
| 4.2 | CPE Compromise from LAN → Extract ISP Provisioning Credentials | | ⛔ | |
| 4.3 | Malicious Subscriber → Lateral Access to ISP Infrastructure | | ⛔ | flagship |
| 4.4 | TR-069 / CWMP Provisioning Abuse | | ⛔ | |
| 4.5 | CPE DNS / DHCP Tampering (Pharming) | | ⛔ | |
| 4.6 | IoT Device Default Credentials (Mirai-style) | | ⛔ | |
| 4.7 | Subscriber as Attack Source & Botnet/C2 Egress (abuse feeds / RPZ) | | ⛔ | depends on threat-feeds + dns-engine |

## S5 — Server Infrastructure (AAA / Web / DNS / Monitoring)

| Scenario | Title | Wazuh rule id(s) | Status | Notes |
|---|---|---|---|---|
| 5.1 | RADIUS Shared Secret & Spoofed Access-Request (Blast-RADIUS) | | ⛔ | |
| 5.2 | Open Resolver / DNS Amplification (server resolver) | | ⛔ | |
| 5.3 | DNS Cache Poisoning (server resolver) | | ⛔ | |
| 5.4 | NGINX Web Server Security | | ⛔ | |
| 5.5 | PHP Application File Upload → Webshell | | ⛔ | |
| 5.6 | Billing/CRM Credential & Password Strength | | ⛔ | |
| 5.7 | Customer Portal Web-Application Security (IDOR / Session / SQLi / XSS) | | ⛔ | |
| 5.8 | ACS / TR-069 (GenieACS) Security (server side) | | ⛔ | |
| 5.9 | Monitoring / NMS Security (Zabbix) | | ⛔ | |
| 5.10 | SSH Brute Force & Known Server CVEs (KEV-prioritised) | | ⛔ | |
| 5.11 | Admin Panel & NMS Web-Application Security (SQLi / auth-bypass / RCE) | | ⛔ | |
| 5.12 | Network Documentation / IPAM (NetBox) Web-App Security | | ⛔ | |

---

*Update this table as rules are written: fill in the Wazuh rule id(s), flip Status, and
note any caveat (e.g. "detects brute force but not the CVE path"). Keep scenario
descriptions themselves only in the S1–S5 files — this is an index, not a copy.*

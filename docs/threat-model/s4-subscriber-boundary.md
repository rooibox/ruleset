# S4 — Subscriber Boundary (CPE / IoT)

**System Assets (section):** subscriber CPE routers (incl. ISP-managed), IoT devices, subscriber line/connection, BNG/PPPoE concentrator, subscriber DNS.

> Two attacker positions: **[WAN]** — external, scans CPE from the Internet; **[LAN/line]** — a malicious subscriber who connected as a client and attacks from the inside. The second is more dangerous and realistic for an ISP — the flagship 4.3 sits there.

## Scenario 4.1 — CPE Exposed Management & Takeover  · [WAN]
- **Description:** CPE management (web/Telnet/SSH/API) exposed on the WAN side + default credentials + known CVEs → device takeover from outside.
- **Type:** [Blackbox] + [Agentic]
- **Position:** [External]
- **Data Assets:** CPE config, credentials, firmware version
- **Security Mechanisms:** Closing management on WAN, changed default credentials, firmware updates
- **Assumptions:** Test CPE on the bench; scan of an agreed range in writing
- **What we audit:** which CPE management ports are reachable from WAN; default/weak credentials; version → CVEs
- **How to reproduce (lab):**
  1. Masscan/Nmap over the agreed range of subscriber public IPs → CPE management ports.
  2. Check default credentials; cross-check the version with CISA KEV.
  3. On a lab CPE of a vulnerable version — confirm access.
- **Pass/fail:** management closed on WAN and patched → pass; reachable/vulnerable → finding.
- **Phases:** Info Gathering — T1595 Masscan/Nmap, T1590 agent; Vuln Assessment — T1190 KEV + T1078.001; Exploitation (lab) — T1190 access

## Scenario 4.2 — CPE Compromise from LAN → Extract ISP Provisioning Credentials  · [LAN]
- **Description:** From the LAN side of one's own CPE (as a subscriber), gain admin and extract ISP provisioning data: PPPoE secret, TR-069/ACS credentials, SNMP community, admin password → reuse against the provider / other CPE.
- **Type:** [Greybox]
- **Position:** [Subscriber]
- **Data Assets:** CPE config, PPPoE secret, ACS URL+credentials, SNMP community, firmware
- **Security Mechanisms:** LAN-side authentication on CPE management, hiding/encrypting credentials in the config, unique per-CPE credentials, config-backup protection
- **Assumptions:** Test ISP-managed CPE on the bench; LAN access as a subscriber
- **What we audit:** whether there is an admin from LAN with no/default credentials; whether PPPoE/ACS credentials are stored in readable form; whether the config can be exported/decrypted; whether credentials are identical across CPE
- **How to reproduce (lab):**
  1. From LAN, enter CPE management (web/Telnet/SSH) — default/absent credentials.
  2. Export the config/backup → extract PPPoE secret, ACS URL+credentials, SNMP community.
  3. Check whether the extracted credentials work on other CPE / infrastructure.
- **Pass/fail:** credentials protected and unique, LAN management under auth → pass; reusable credentials extracted → **critical** finding.
- **Phases:** Info Gathering — T1590 agent (model/firmware); Vuln Assessment — T1078.001 (LAN default) + T1552 (credentials in config); Exploitation (lab) — T1552 extraction and reuse check

## Scenario 4.3 — Malicious Subscriber → Lateral Access to ISP Infrastructure  · [LAN/line] — FLAGSHIP
- **Description:** What a paying subscriber on a real line can reach: things that should be isolated — management VLAN, RADIUS, BNG/PPPoE concentrator, billing/portal, OLT, device SNMP. The central question of the whole subscriber boundary.
- **Type:** [Greybox]
- **Position:** [Subscriber]
- **Data Assets:** Reachability of management/service networks, RADIUS, billing/portal, infrastructure devices
- **Security Mechanisms:** Isolation of the subscriber VLAN from service networks, ACL on the BNG, RADIUS only for the NAS, separate management VLAN, firewall on the infrastructure
- **Assumptions:** A provisioned test line/account; activity only against the test infrastructure/bench
- **What we audit:** what is reachable from the subscriber line — router/OLT management addresses, RADIUS 1812, billing/portal/ACS, SNMP; whether the subscriber segment is separated from the service one
- **How to reproduce (lab):**
  1. From the test line — Nmap/traceroute toward known service subnets and the gateway/BNG → what responds.
  2. Attempt to reach RADIUS, device management, billing/portal/ACS, SNMP.
  3. Check whether the management VLAN is visible from the subscriber port.
- **Pass/fail:** subscriber sees only the Internet, service networks unreachable → pass; any infrastructure service reachable → finding (severity by service).
- **Phases:** Info Gathering — T1590 Nmap/traceroute (service subnets); Vuln Assessment — T1046 (reachability of management/RADIUS/billing); Exploitation (lab) — T1210 confirm access to an infrastructure service

## Scenario 4.4 — TR-069 / CWMP Provisioning Abuse  · [LAN/network]
- **Description:** The subscriber side of CWMP: weak/absent mutual CPE↔ACS authentication, an open CWMP session, ACS spoofing → push config/firmware to CPE, mass CPE hijack. Pairs with 5.8 (the ACS server).
- **Type:** [Greybox]
- **Position:** [Internal] + [Subscriber]
- **Data Assets:** CWMP sessions, provisioning parameters, ACS URL/credentials
- **Security Mechanisms:** TLS + mutual CWMP authentication, unique CPE credentials, ACS unreachable from the subscriber segment
- **Assumptions:** Test CPE + lab ACS; impact only on test devices
- **What we audit:** whether CWMP is encrypted (TLS); whether the CPE authenticates its ACS; whether the ACS/CWMP is reachable from the subscriber segment; whether CPE credentials are identical
- **How to reproduce (lab):**
  1. tcpdump the CPE CWMP session → TLS or cleartext.
  2. Stand up a rogue ACS (+ DNS/URL spoofing) → will the CPE accept config from a foreign ACS.
  3. Check reachability of the real ACS from the subscriber line.
- **Pass/fail:** CWMP under TLS+auth, ACS isolated → pass; CPE accepts a foreign ACS / CWMP is open → finding.
- **Phases:** Info Gathering — T1590 tcpdump (CWMP); Vuln Assessment — T1046 (TLS/auth/reachability); Exploitation (lab) — T1557 rogue ACS

## Scenario 4.5 — CPE DNS / DHCP Tampering (Pharming)  · [LAN]
- **Description:** DNS/DHCP tampering on the CPE (from LAN or via a CPE web vulnerability) → redirect of the subscriber to phishing/malware (pharming).
- **Type:** [Greybox]
- **Position:** [Subscriber]
- **Data Assets:** CPE DNS/DHCP settings, subscriber traffic
- **Security Mechanisms:** CPE management protection, forced provider DNS, no CSRF in the CPE web interface
- **Assumptions:** Test CPE on the bench
- **What we audit:** whether DNS can be changed on the CPE from LAN with no/default credentials; whether CSRF exists in the web interface; whether provider DNS is forced
- **How to reproduce (lab):**
  1. From LAN, change DNS on the CPE to a controlled one → from a test client, check the redirect.
  2. Check CSRF — auto DNS change via a malicious page without login.
- **Pass/fail:** DNS cannot be changed without auth / forced provider DNS → pass; tampering succeeds → finding.
- **Phases:** Info Gathering — T1590 agent; Vuln Assessment — T1078.001 / T1190 (access/CSRF); Exploitation (lab) — T1557 DNS tampering

## Scenario 4.6 — IoT Device Default Credentials (Mirai-style)  · [LAN]
- **Description:** IoT on the subscriber LAN with open Telnet/SSH and default credentials → botnet recruitment, a foothold in the segment. (Subscriber zone; for the ISP, egress controls and segmentation of ISP-managed IoT matter.)
- **Type:** [Blackbox]
- **Position:** [Subscriber]
- **Data Assets:** IoT devices, their credentials
- **Security Mechanisms:** Changed default credentials, closing Telnet/SSH, segmentation of ISP-managed IoT, egress filters
- **Assumptions:** Test IoT on the bench; controlled wordlist
- **What we audit:** whether Telnet/SSH are open on IoT; default credentials (Mirai wordlist); known CVEs
- **How to reproduce (lab):**
  1. Nmap over the LAN → 23/22 on IoT.
  2. Check default credentials against a known wordlist; cross-check with CVEs.
- **Pass/fail:** closed / credentials changed → pass; default/open → finding.
- **Phases:** Info Gathering — T1595 Nmap; Vuln Assessment — T1078.001; Exploitation (lab) — T1110 limited brute force

## Scenario 4.7 — Subscriber as Attack Source & Botnet/C2 Egress (abuse feeds / RPZ)  · [LAN/line]
- **Description:** A subscriber (compromised CPE/IoT) as a source of outbound malicious activity: DDoS, outbound scanning, spoofing, **traffic to botnet C2**. A check of egress controls and botnet-activity detection via **DNS-RPZ with abuse.ch feeds (URLhaus/Feodo Tracker) and Spamhaus (DROP/EDROP)** and **per-subscriber anomalies**.
- **Type:** [Greybox]
- **Position:** [Subscriber]
- **Data Assets:** Per-subscriber NetFlow, traffic counters
- **Security Mechanisms:** uRPF on subscriber interfaces, per-subscriber rate-limit, egress filters (anti-spoofing), **DNS-RPZ with abuse.ch/Spamhaus feeds** (block C2 resolution), **per-subscriber anomaly / NetFlow detection** of botnet traffic
- **Assumptions:** Test line; controlled load against your own test host, no external victims
- **What we audit:** whether spoofed-source is dropped (uRPF); whether per-subscriber limits exist; whether outbound scanning/anomalies are filtered; **whether abuse.ch/Spamhaus RPZ feeds are wired in and known-C2 resolution is blocked**; whether botnet traffic is detected by per-subscriber anomalies
- **How to reproduce (lab):**
  1. From the line — packets with a spoofed source → do they leave the network.
  2. Controlled outbound scan/load against your own test host → do the limits trigger.
  3. From a test CPE — resolve a domain from an abuse.ch feed (test/sinkhole listing) → does RPZ block it; generate an anomalous per-subscriber pattern → does it land in detection (NetFlow/SIEM).
- **Pass/fail:** spoofing dropped, limits trigger, C2 resolution blocked by RPZ and the anomaly detected → pass; spoofing passes / no RPZ feeds / botnet traffic invisible → finding.
- **Phases:** Info Gathering — T1590 NetFlow/tcpdump; Vuln Assessment — T1046 (egress/uRPF/limits) + RPZ-feed check (abuse.ch/Spamhaus); Exploitation (lab) — T1498 / T1595 controlled load + T1071.004 C2-resolution emulation (RPZ-block check)

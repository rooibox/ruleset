# S3 — Access Layer (GPON + Wireless)

**System Assets (section):** GPON/FTTH OLT (e.g. Huawei MA5608), subscriber ONT/CPE; wireless network (MikroTik radios/AP, PtMP/PtP, subscriber stations), aggregation switches, subscriber VLANs.

> ISPs often run both GPON and wireless (WISP) access. Key difference: in **GPON** the subscriber is isolated by the OLT (if isolation is actually enabled — checked in 3.6); in **Wireless** subscribers are often in a shared bridge segment, so L2 attacks (no client isolation, ARP-spoofing/MITM, rogue DHCP) are especially realistic. L2 vectors (STP manipulation, VLAN hopping, MAC-flooding, broadcast storm) are checked explicitly: on the access layer overall (3.1–3.3) and on the GPON/OLT itself (3.6) — concluding where they apply and where they are suppressed by isolation/config. Each card is tagged with the access type.

## Scenario 3.1 — Subscriber Isolation & L2 MITM  · [Wireless]
- **Description:** In a shared wireless bridge segment without client isolation, a subscriber sees neighbours at L2 and can intercept their traffic (ARP-spoofing → MITM). In GPON the OLT isolates; there this is a check that isolation is actually enabled.
- **Type:** [Greybox]
- **Position:** [Subscriber]
- **Data Assets:** Neighbouring subscribers' traffic, ARP tables, subscriber gateway/DNS
- **Security Mechanisms:** Client/station isolation on radio/AP, per-subscriber VLAN, ARP inspection, no L2 between subscribers
- **Assumptions:** Two test subscribers on the same radio/segment (lab); impact only on the test stations
- **What we audit:** whether client isolation is enabled on radio/AP; whether subscribers see each other at L2; whether ARP inspection works; (GPON — does the OLT actually isolate)
- **How to reproduce (lab):**
  1. Two test subscribers on the same AP/radio.
  2. From subscriber A — arp-scan/netdiscover: is subscriber B visible.
  3. If visible — ARP-spoofing (arpspoof/ettercap) → check whether B's traffic is intercepted (MITM).
  4. Repeat with client isolation enabled — record the difference.
- **Pass/fail:** subscribers do not see each other at L2, MITM impossible → pass; neighbour visible / interception succeeds → finding.
- **Phases:** Info Gathering — T1590 arp-scan/tcpdump (neighbours, ARP); Vuln Assessment — T1046 (isolation/ARP-inspection checks); Exploitation (lab) — T1557.002 arpspoof/ettercap (ARP MITM between test subscribers)

## Scenario 3.2 — Rogue DHCP / PPPoE Server  · [Wireless]
- **Description:** In a shared wireless segment a subscriber stands up a rogue DHCP/PPPoE server → hijack of neighbours' sessions, gateway/DNS spoofing (MITM, phishing).
- **Type:** [Greybox]
- **Position:** [Subscriber]
- **Data Assets:** DHCP leases, PPPoE sessions, subscriber gateway/DNS
- **Security Mechanisms:** DHCP snooping, client isolation, PPPoE only on trusted interfaces, ARP inspection
- **Assumptions:** Two test subscribers on the same segment (lab); rogue service in an isolated segment
- **What we audit:** whether DHCP snooping / trusted ports exist; whether subscribers are isolated so a rogue is not visible to a neighbour
- **How to reproduce (lab):**
  1. tcpdump — DHCP/PPPoE discovery on the segment.
  2. Stand up a rogue DHCP/PPPoE (Yersinia/dhcpstarv) from a test subscriber.
  3. From the second subscriber, check whether it receives an address/session from the rogue.
- **Pass/fail:** snooping/isolation prevents the rogue from serving a neighbour → pass; neighbour received a spoofed address/session → finding.
- **Phases:** Info Gathering — T1590 tcpdump; Vuln Assessment — T1046 (snooping/isolation); Exploitation (lab) — T1557.003 Yersinia/dhcpstarv

## Scenario 3.3 — Broadcast Storm / Flooding  · [Wireless + switched]
- **Description:** A subscriber as a source of a storm (loop/flood) or CAM overflow → segment degradation, in wireless — airtime burn; interception attempt via unknown-unicast flooding.
- **Type:** [Greybox]
- **Position:** [Subscriber]
- **Data Assets:** CAM table, segment availability/airtime, subscriber traffic
- **Security Mechanisms:** storm-control, broadcast/multicast rate-limit, port/station-security, loop-protect
- **Assumptions:** Isolated lab; load limited to agreed thresholds
- **What we audit:** whether storm-control/loop-protect is enabled; whether there is a per-subscriber broadcast/multicast limit
- **How to reproduce (lab):**
  1. From a test subscriber — a broadcast/multicast storm generator → measure availability/airtime.
  2. macof — CAM overflow → check unknown-unicast flooding.
  3. Repeat with limits enabled — record the difference.
- **Pass/fail:** storm/flood suppressed by limits → pass; segment degrades or flooding starts → finding.
- **Phases:** Info Gathering — T1590 tcpdump; Vuln Assessment — T1046 (storm-control/limits); Exploitation (lab) — T1499 macof + T1498 broadcast generator

## Scenario 3.4 — OLT Management Exposure (e.g. Huawei MA5608)  · [GPON]
- **Description:** OLT management: Telnet/SSH, default SNMP community, default/weak vendor credentials, access from the subscriber/service segment → control over all subscribers' access.
- **Type:** [Blackbox] + [Agentic]
- **Position:** [Internal] + [Subscriber]
- **Data Assets:** OLT config, management credentials, SNMP community, subscriber profiles
- **Security Mechanisms:** Dedicated management VLAN, ACL, SSH/SNMPv3, changed default credentials, up-to-date firmware
- **Assumptions:** Test on a lab OLT or by written agreement; management-segment access agreed
- **What we audit:** whether 23/22/161 of the OLT are reachable from the subscriber/service segment; default vendor credentials; SNMP community (public/private); firmware version against CVEs
- **How to reproduce (lab):**
  1. Nmap to the OLT (23/22/161) from different segments — from where reachable.
  2. Check default vendor accounts; snmpwalk with the default community.
  3. Confirm login to management (without changing production configuration).
- **Pass/fail:** management in a separate management VLAN, credentials/community changed → pass; reachable from the subscriber segment or default credentials → critical finding.
- **Phases:** Info Gathering — T1595 Nmap, T1590 agent (banners/version); Vuln Assessment — T1078.001 (default vendor) + SNMP default; Exploitation (lab) — T1021 login confirmation

## Scenario 3.5 — Wireless Infrastructure Management Exposure  · [Wireless]
- **Description:** Radios/APs/base stations (MikroTik wireless) with management open from the subscriber segment or over the air: default/weak credentials, open Winbox/SSH/API/web, unprotected bridge, weak WPA/radio authentication → access-segment takeover.
- **Type:** [Blackbox] + [Agentic]
- **Position:** [Internal] + [Subscriber]
- **Data Assets:** Radio/AP config, management credentials, wireless authentication parameters
- **Security Mechanisms:** Management in a management VLAN/ACL, changed default credentials, up-to-date RouterOS, strong WPA2/WPA3, disabling extra services on the radio
- **Assumptions:** Test on a lab radio/AP or by written agreement; scan from the subscriber segment/air
- **What we audit:** whether Winbox/22/8728/80 are reachable on the radio from the subscriber segment; default credentials; RouterOS version against CVEs; strength of wireless authentication
- **How to reproduce (lab):**
  1. From the subscriber segment — Nmap over the radio/AP management ports.
  2. Check default/weak credentials; cross-check RouterOS version with CVEs (links to 2.1/2.2).
  3. Assess wireless authentication (open network/weak key) on a test radio.
- **Pass/fail:** management unreachable from the subscriber segment, credentials and firmware in order, strong authentication → pass; open management / default credentials / weak key → finding.
- **Phases:** Info Gathering — T1595 Nmap, T1590 agent (model/version); Vuln Assessment — T1078.001 (default credentials) + T1190 (version→CVE); Exploitation (lab) — T1133 confirm access to radio management

## Scenario 3.6 — GPON Access-Layer L2 Isolation & VLAN Segmentation  · [GPON]
- **Description:** An explicit check of the L2 surface on GPON: STP manipulation, VLAN hopping, MAC-flooding, broadcast storm — do they apply on the OLT itself. On a correctly configured OLT subscribers are isolated (VLAN 1:1 / port-isolate; N:1 without isolation is a risk), and STP/BPDU do not reach the ONT. The scenario checks whether vendor isolation is **actually enabled** rather than assumed — implemented differently across vendors and modes.
- **Type:** [Greybox]
- **Position:** [Subscriber]
- **Data Assets:** Neighbouring subscribers' traffic, subscriber VLANs, OLT CAM/forwarding, service-port config
- **Security Mechanisms:** VLAN-per-subscriber (1:1) or port-isolate in N:1, no L2 ONT↔ONT, broadcast/multicast suppression on the OLT, BPDU filtering, no trunk on the subscriber port
- **Assumptions:** Test on a lab OLT or by written agreement; two test ONTs on one PON port; impact only on the test lines
- **What we audit:** VLAN mode on the OLT (1:1 vs N:1) and whether port-isolate is enabled; whether two ONTs see each other at L2; whether VLAN hopping (double-tag/trunk-misconfig) reaches the management/other VLAN; whether MAC-flooding/broadcast-storm is suppressed by the OLT; whether BPDUs (STP) from the subscriber side are filtered
- **How to reproduce (lab):**
  1. Two test ONTs on one PON port of the OLT.
  2. From ONT A — arp-scan/tcpdump: is ONT B visible at L2 (isolation check).
  3. VLAN hopping: send double-tagged (802.1Q QinQ) frames → do they land in the management/other VLAN.
  4. macof — CAM overflow; broadcast generator → measure whether suppression triggers.
  5. Send a BPDU from the subscriber port → does the OLT accept it (it should filter).
- **Pass/fail:** ONTs isolated, VLAN hopping impossible, storm/flood suppressed, BPDUs filtered → pass; isolation off (N:1 without port-isolate) / VLAN hopping passes / no suppression → finding.
- **Phases:** Info Gathering — T1590 arp-scan/tcpdump (neighbours, VLAN); Vuln Assessment — T1046 (VLAN mode/isolate/suppression on the OLT); Exploitation (lab) — T1557.002 (L2 between ONTs) + T1499 macof/broadcast (on the test lines)

# S1 — Internet Edge / Upstream Boundary

**System Assets (section):** border/edge router (MikroTik RouterOS, e.g. CCR-series — NAT/edge),
public IP ranges, edge interfaces, management and service ports.

> **BGP scope.** Active prefix hijack is not performed against production: typical SME-ISPs sit
> on 1–2 upstreams with a default route, and inbound hijack filtering is the upstream's domain.
> Instead BGP hygiene and session protection are audited: **1.4** — RPKI/ROA/route objects +
> prefix-list/max-prefix + anomaly monitoring (prefix-count/session-state) to detect route-leak/hijack;
> **1.5** — session protection (MD5/TCP-AO, GTSM) and a forged-packet session reset in the lab.
> The rest of the edge (1.1–1.3) is what actually brings a network down.

## Scenario 1.1 — Border Router DoS / Resource Exhaustion
- **Description:** The highest-impact edge risk: take down the border router → the whole network behind it drops. Router resilience to overload of open ports/services (flood on 179/management/any open port), CPU and connection-table exhaustion, and known RouterOS DoS CVEs.
- **Type:** [Greybox]
- **Position:** [External] + [Subscriber]
- **Data Assets:** Router availability and forwarding, connection table, control-plane CPU
- **Security Mechanisms:** Firewall on service/management ports, connection-limit, rate-limit, control-plane protection, up-to-date RouterOS
- **Assumptions:** Bench replica of the production config; load generated in an isolated segment with no impact on production
- **What we audit:** which router ports are reachable from WAN and LAN; presence of rate-/connection-limit and firewall on 179/8291/22/161/80; RouterOS version against known DoS CVEs; whether junk traffic to service ports loads the control-plane CPU
- **How to reproduce (lab):**
  1. RouterOS instance (e.g. CHR) with a ported production config + a load generator (hping3/Scapy) in an isolated segment.
  2. SYN/UDP/ICMP flood at high pps, in turn, against open ports (179, 8291, 22, 161, 80) — measure router CPU and reachability of the network behind it.
  3. Exhaust the connection table / management (Winbox) sessions.
  4. Compare the RouterOS version against known DoS CVEs.
  5. Repeat with firewall/rate-limit enabled — record the difference.
- **Pass/fail:** under load, CPU does not peg at 100% and forwarding holds → pass. Any flood on an open port drops the router/network → critical finding.
- **Phases:** Info Gathering — T1595 Nmap (open router ports from WAN/LAN); Vuln Assessment — T1046 (rate-limit/firewall checks) + version-vs-DoS-CVE; Exploitation (lab) — T1499 / T1498 hping3/Scapy (flood, measure CPU/network drop)

## Scenario 1.2 — Management Plane Exposure from WAN + Known CVE
- **Description:** Router management interfaces reachable from WAN (Winbox, SSH, API, SNMP, web, Telnet) + known RouterOS CVEs → unauthorized access and device takeover. The same interfaces are often reachable from the subscriber side too.
- **Type:** [Blackbox] + [Agentic]
- **Position:** [External] + [Subscriber]
- **Data Assets:** Device config, management credentials, SNMP community
- **Security Mechanisms:** ACL/allowed-address on management ports, disabling unused services, SNMPv3, up-to-date RouterOS
- **Assumptions:** External vantage point (Kali via VPN); scan range agreed in writing
- **What we audit:** which management ports are exposed to WAN; default/weak credentials; default SNMP community; RouterOS version against exploitable CVEs (links to 2.1/2.2)
- **How to reproduce (lab):**
  1. From an external point — Masscan/Nmap on the router's public IPs: Winbox/8291, 22, 8728, 161, 80, 23.
  2. Nmap NSE — versions and default services; check for default SNMP community.
  3. Compare the RouterOS version against CISA KEV; on a bench replica of a vulnerable version — confirm access (Winbox PoC).
- **Pass/fail:** management ports unreachable from WAN and version patched → pass. Any management interface reachable externally or a vulnerable version → finding (severity by takeover potential).
- **Phases:** Info Gathering — T1595 Masscan/Nmap, T1590 agent; Vuln Assessment — T1046 Nmap NSE + SNMP default + KEV cross-check; Exploitation (lab) — T1133 confirm external access, T1552 PoC on the bench

## Scenario 1.3 — Source IP Spoofing & DDoS Reflector Exposure (uRPF / BCP 38)
- **Description:** Can the network be used as a source of spoofed traffic and as a DDoS reflector: no ingress filtering (BCP 38/uRPF), open outward-facing UDP services with amplification (DNS/NTP/SNMP).
- **Type:** [Greybox]
- **Position:** [External] + [Subscriber]
- **Data Assets:** uRPF/filter policies, NetFlow, open UDP services
- **Security Mechanisms:** uRPF (strict/loose), ingress ACL (BCP 38), closing/limiting open UDP services
- **Assumptions:** Spoofed-source packets from an isolated test segment; reflector testing only against your own services, never external victims
- **What we audit:** whether uRPF/ingress filtering is applied on subscriber and edge interfaces; which UDP services are reachable from WAN and their amplification factor
- **How to reproduce (lab):**
  1. From the test segment, send packets with a spoofed source (Scapy/hping3) → check whether they leave the network (uRPF should drop them).
  2. From WAN — Nmap over open UDP (53/123/161); against your own service, measure the amplification factor (dig ANY, etc.).
- **Pass/fail:** spoofed-source dropped and no open amplifiers → pass. Spoofing passes or an open amplifier exists → finding.
- **Phases:** Info Gathering — T1590 traceroute/Nmap; Vuln Assessment — T1046 Nmap (open UDP, amplification); Exploitation (lab) — T1498.002 Scapy/hping3 (test uRPF and reflector against own services)

## Scenario 1.4 — BGP Prefix Origin & RPKI/ROA Validation (baseline)
- **Description:** A baseline audit of BGP hygiene (not an active hijack): for the operator's ASN and prefixes, a script checks for valid ROAs (RPKI), correct route/route6 objects and origin-AS in the RIR database, and absence of RPKI-invalid. Output — how well the prefix is protected against hijack; active interception in production is not performed (upstream's domain, see the S1 note). Also recorded: presence of **prefix-list/max-prefix** on the border and **anomaly monitoring** (prefix-count/origin/session-state) for early route-leak/hijack detection.
- **Type:** [Agentic] (script)
- **Position:** [External]
- **Data Assets:** ASN and prefixes, ROA/RPKI status, RIR DB objects (route/route6, origin)
- **Security Mechanisms:** Valid ROAs on all announced prefixes, up-to-date route objects in the RIR, RPKI ROV at the upstream
- **Assumptions:** ASN/prefixes are known; queries only to public sources (RIPEstat API, RPKI validators) — passive, no impact on routing
- **What we audit:** ROA present on each announced prefix; RPKI status (valid / invalid / not-found); route/route6 and origin-AS registered in the RIR; real origin matches the registered one; **prefix-list (ingress/egress)** and **max-prefix limit** configured on the border; anomaly monitoring in place — spikes in **prefix-count**, change of **origin-AS**, **BGP session-state** flaps (route-leak/hijack detection)
- **How to reproduce (script):**
  1. Input — ASN and the list of prefixes.
  2. Query the RIPEstat API (routing-status, rpki-validation, whois) per prefix.
  3. Optionally cross-check with a local validator (routinator / rpki-client).
  4. Report: prefix → ROA? → RPKI status → route object in RIR? → origin matches? → prefix-list/max-prefix on border? → prefix-count/origin/session-state monitoring configured?
- **Pass/fail:** all prefixes with a valid ROA and correct RIR objects → pass; any not-found/invalid or missing route object → finding (prefix vulnerable to hijack — record exactly what is missing).
- **Phases:** Info Gathering — T1590 RIPEstat API (ASN/prefixes); Vuln Assessment — T1590 ROA/RPKI/whois validation by script; Exploitation — N/A (passive audit, no active hijack)

## Scenario 1.5 — BGP Session Protection & Spoofed-Packet Session Reset (MD5 / GTSM)
- **Description:** Is the BGP session with the upstream protected against interference by forged packets. BGP runs over TCP/179, so an attacker spoofing the peer's source IP can attempt to reset or inject the session (TCP RST / forged BGP). Off-path this requires guessing the TCP sequence (hard); on-path (in a lab between router and test peer) it is trivial. Check TCP-MD5/TCP-AO, GTSM (TTL-security) and anti-spoofing.
- **Type:** [Greybox]
- **Position:** [External] (forged packets from WAN/transit)
- **Data Assets:** BGP session state, routing table, reachability of the network behind the border
- **Security Mechanisms:** TCP-MD5 or TCP-AO on the session, GTSM/TTL-security (RFC 5082), BCP 38/uRPF at the upstream (anti-spoofing), filter on 179 (accept only from the peer address)
- **Assumptions:** Lab test (RouterOS CHR + test BGP peer FRR/BIRD); forged packets only in an isolated lab segment, no impact on production sessions
- **What we audit:** whether MD5/TCP-AO is configured on the session; whether GTSM is enabled (accept only TTL=255); whether forged TCP RST/BGP packets are dropped; whether port 179 is reachable from untrusted addresses
- **How to reproduce (lab):**
  1. Bring up a BGP session between a RouterOS CHR and a test peer (FRR/BIRD) in an isolated segment.
  2. From an on-path test host, spoof the peer source IP and send TCP RST / forged BGP (Scapy) → does the session reset.
  3. Enable MD5/TCP-AO and GTSM → repeat → forged packets must be dropped.
  4. Check the filter on 179 (accept only from the peer address).
- **Pass/fail:** session protected by MD5/TCP-AO + GTSM, forged packet has no effect → pass; the session can be reset/injected by a forged packet → **critical** finding (BGP break = upstream outage).
- **Phases:** Info Gathering — T1590 tcpdump/Nmap (179, session parameters); Vuln Assessment — T1046 (MD5/GTSM/filter on 179); Exploitation (lab) — T1498 Network DoS (spoofed TCP RST → session break) + T1565.002 (forged BGP injection) Scapy on the bench

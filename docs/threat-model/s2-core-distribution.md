# S2 — Core / Distribution (MikroTik RouterOS)

**System Assets (section):** MikroTik RouterOS core/edge routers acting as PPPoE concentrators (BNG, ×3), a core switch (e.g. CRS-series) and a distribution switch.

> Boundary with 1.2: 1.2 answers "is management reachable **from WAN**" (perimeter, blackbox). S2 answers "what breaks **on the device itself** once management can be reached" (from the subscriber/management segment or as a result of 1.2). So actual CVE exploitation and credential work live here.

## Scenario 2.1 — RouterOS CVE-2018-14847 (Winbox Unauth Credential Disclosure)
- **Description:** The flagship MikroTik vulnerability: on unpatched RouterOS, Winbox allows reading a credential file **without authentication** → extract the admin login/password → full takeover. Still widely unpatched at SME-ISPs.
- **Type:** [Greybox] + [Agentic]
- **Position:** [Internal] + [Subscriber]
- **Data Assets:** RouterOS credential store (user.dat), config, firmware version
- **Security Mechanisms:** Up-to-date RouterOS (≥ 6.42.1), ACL/allowed-address on Winbox/8291, disabling Winbox where unused
- **Assumptions:** Bench replica with a deliberately vulnerable version; scope agreed in writing
- **What we audit:** RouterOS version (vulnerable < 6.42.1 / 6.43rc); Winbox/8291 reachable; whether patched
- **How to reproduce (lab):**
  1. RouterOS CHR with a vulnerable version (e.g. 6.40.x), Winbox/8291 open.
  2. Nmap → confirm 8291 and grab the version.
  3. PoC (WinboxExploit / MikroTik tools) → extract user.dat → decrypt credentials.
  4. Log in with the extracted credentials → confirm full access.
- **Pass/fail:** credentials extracted and login succeeds → **critical** finding; version patched / Winbox closed → pass.
- **Phases:** Info Gathering — T1595 Nmap (8291), T1590 agent (version); Vuln Assessment — T1190 cross-check with CISA KEV (CVE-2018-14847); Exploitation (lab) — T1552 WinboxExploit (credential extraction)

## Scenario 2.2 — Outdated RouterOS → Known CVE Chain (incl. CVE-2023-30799 Privesc)
- **Description:** A general "outdated RouterOS = a set of known CVEs" check. Key one — CVE-2023-30799: admin → super-admin (full control). Chain: credentials from 2.1/2.3 → escalation → persistent control.
- **Type:** [Greybox]
- **Position:** [Internal]
- **Data Assets:** Device config, account privileges, firmware version
- **Security Mechanisms:** Up-to-date RouterOS, least privilege, restricted Winbox/API, regular updates
- **Assumptions:** For 30799, a valid admin account (from 2.1/2.3) + Winbox access; a vulnerable version in the lab
- **What we audit:** RouterOS version → match against CISA KEV / vendor advisories; presence of admin access as a precondition
- **How to reproduce (lab):**
  1. Nmap/agent → RouterOS version on all front devices.
  2. Match the version against a CVE database (KEV prioritised).
  3. On a bench of the vulnerable version with admin credentials — PoC CVE-2023-30799 → obtain super-admin.
  4. Confirm control (access to protected functions) and roll back.
- **Pass/fail:** super-admin obtained / an exploitable CVE confirmed → finding (severity by CVE); versions patched → pass.
- **Phases:** Info Gathering — T1590 agent (versions); Vuln Assessment — T1190 CISA KEV cross-check; Exploitation (lab) — T1068 PoC CVE-2023-30799

## Scenario 2.3 — Default / Weak Credentials & Brute Force (SSH / Winbox / API)
- **Description:** Default (admin/blank) and weak passwords, and no brute-force protection on SSH / Winbox / API — a direct path to takeover without exploits.
- **Type:** [Blackbox]
- **Position:** [Internal] + [Subscriber]
- **Data Assets:** Device accounts, password policy
- **Security Mechanisms:** Strong passwords, rate-limit/lockout (e.g. firewall address-list on failed logins), ACL on management ports
- **Assumptions:** Controlled wordlist, agreed thresholds, off-peak
- **What we audit:** whether the default admin account with no password is active; brute-force protection on 22/8291/8728; password policy
- **How to reproduce (lab):**
  1. Nmap → open 22/8291/8728.
  2. Check default admin/blank.
  3. Hydra/ncrack — limited brute force with an agreed wordlist; record whether lockout/rate-limit triggers.
- **Pass/fail:** default/weak credentials found or no brute-force protection → finding; otherwise pass.
- **Phases:** Info Gathering — T1595 Nmap; Vuln Assessment — T1078.001 (default accounts); Exploitation (lab) — T1110 Hydra/ncrack

## Scenario 2.4 — Exposed Services & Management on Core/Distribution (FTP / Web / Telnet / API / SNMP)
- **Description:** Same as 1.2 but for **core/distribution devices and from the inside**: which services are open at all (FTP, web-admin, Telnet, API 8728, SNMP, Winbox, unused), from where they are reachable (subscriber/management segment), plus cleartext credential capture and config read via default SNMP. 1.2 looks at the perimeter from WAN — here the internal surface.
- **Type:** [Greybox]
- **Position:** [Internal] + [Subscriber]
- **Data Assets:** Open device services, management sessions, SNMP community, config via SNMP/FTP
- **Security Mechanisms:** Disabling unused services (FTP/www/Telnet), SSH / API-SSL (8729), SNMPv3, ACL on management, dedicated management VLAN
- **Assumptions:** Test host in the subscriber/management segment (lab); capture of test traffic only
- **What we audit:** full list of open ports on each core/distro device (21 FTP, 80/443 web, 23 Telnet, 8728 API, 161 SNMP, 8291 Winbox); from where reachable; cleartext or not; default FTP/web credentials; SNMP community; service versions → CVEs
- **How to reproduce (lab):**
  1. Full Nmap scan of each device from the subscriber and the management segment — what is actually open and from where.
  2. On open FTP/web/Telnet — banners, default credentials, access.
  3. tcpdump on a cleartext-protocol login → credential capture; snmpwalk with the default community → config read.
  4. Cross-check open-service versions against CVEs.
- **Pass/fail:** only required services open, encrypted, in the management VLAN → pass; any extra/cleartext/default service (FTP, web, Telnet, SNMP public) reachable from the subscriber segment → finding.
- **Phases:** Info Gathering — T1595 Nmap (full scan from different segments); Vuln Assessment — T1046 Nmap NSE (services/versions/SNMP default) + T1078.001 (default FTP/web credentials); Exploitation (lab) — T1040 tcpdump + snmpwalk (capture/read)

## Scenario 2.5 — RouterOS DNS Cache Abuse (Open Resolver + Cache Poisoning → Subscriber Redirect)
- **Description:** MikroTik often serves DNS to subscribers itself (`allow-remote-requests`). Risks: the router as an **open resolver** (DDoS amplification, see 1.3) and **cache poisoning** → redirect of all subscribers to phishing/malware. Realistic and reproducible.
- **Type:** [Greybox]
- **Position:** [External] + [Subscriber]
- **Data Assets:** Router DNS cache, static DNS records, subscriber DNS queries
- **Security Mechanisms:** DNS only for own networks (ACL), `allow-remote-requests` without WAN exposure, upstream DNSSEC resolver, minimised TTL window
- **Assumptions:** Bench replica of the router with DNS cache enabled; injection in an isolated segment
- **What we audit:** whether the DNS cache is enabled on the router; whether it answers from WAN (open resolver); any static spoofed records; TXID/port entropy
- **How to reproduce (lab):**
  1. Check `ip dns` on the replica: `allow-remote-requests`, reachability of 53 from WAN.
  2. From WAN — dig to the router: does it answer recursively (open resolver) → measure amplification.
  3. In an isolated segment — attempt to slip a forged answer within the query window (Scapy) → check whether the spoofed record lands in the cache.
  4. Inspect static DNS records for tampering.
- **Pass/fail:** router is not an open resolver and the cache is not poisoned → pass; answers externally / accepts a forged answer → finding (severity — subscriber redirect).
- **Phases:** Info Gathering — T1590 (DNS config), T1595 Nmap (53); Vuln Assessment — T1046 dig (open resolver, entropy); Exploitation (lab) — T1557 Scapy (cache-poisoning attempt)

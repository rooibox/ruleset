# S2 — Core / Distribution (MikroTik RouterOS)

**System Assets (section):** MikroTik RouterOS core/edge routers acting as PPPoE concentrators (BNG, ×3), a core switch (e.g. CRS-series) and a distribution switch.

> Boundary with 1.2: 1.2 answers "is management reachable **from WAN**" (perimeter, blackbox). S2 answers "what breaks **on the device itself** once management can be reached" (from the subscriber/management segment or as a result of 1.2). So actual CVE exploitation and credential work live here.

## Scenarios

- [2.1 — RouterOS CVE-2018-14847 (Winbox Unauth Credential Disclosure)](2.1-routeros-cve-2018-14847-winbox-unauth-credential-disclosure.md)
- [2.2 — Outdated RouterOS → Known CVE Chain (incl. CVE-2023-30799 Privesc)](2.2-outdated-routeros-known-cve-chain-incl-cve-2023-30799-privesc.md)
- [2.3 — Default / Weak Credentials & Brute Force (SSH / Winbox / API)](2.3-default-weak-credentials-and-brute-force-ssh-winbox-api.md)
- [2.4 — Exposed Services & Management on Core/Distribution (FTP / Web / Telnet / API / SNMP)](2.4-exposed-services-and-management-on-core-distribution-ftp-web-telnet-api-snmp.md)
- [2.5 — RouterOS DNS Cache Abuse (Open Resolver + Cache Poisoning → Subscriber Redirect)](2.5-routeros-dns-cache-abuse-open-resolver-cache-poisoning-subscriber-redirect.md)

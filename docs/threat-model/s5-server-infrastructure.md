# S5 — Server Infrastructure (AAA / Web / DNS / Monitoring)

**System Assets (section):** RADIUS/AAA (e.g. FreeRADIUS), server-side DNS resolver (e.g. PowerDNS/Knot + RPZ), reverse proxy / web front (e.g. NGINX), ISP billing/CRM platform, subscriber portal, ACS/TR-069 (e.g. GenieACS), NMS (e.g. Zabbix), Linux servers.

> DNS boundary (both router and server): **5.2/5.3 — the dedicated server resolver** (PowerDNS/Knot); DNS **on the MikroTik router** — in 2.5; **RPZ blocking of C2 via abuse.ch/Spamhaus feeds** (botnet detection) — in 4.7 (subscriber egress).

## Scenario 5.1 — RADIUS Shared Secret & Spoofed Access-Request
- **Description:** RADIUS robustness: weak shared secret, acceptance of a forged Access-Request from an unknown NAS; additionally Blast-RADIUS (CVE-2024-3596). Compromising RADIUS = control over subscriber authentication.
- **Type:** [Greybox]
- **Position:** [Internal] + [Subscriber]
- **Data Assets:** RADIUS shared secret, subscriber credentials, RADIUS logs
- **Security Mechanisms:** Long random shared secret, NAS allowlist, Message-Authenticator, RADSEC, up-to-date version
- **Assumptions:** Test NAS/client on the bench; impact on the test RADIUS
- **What we audit:** shared-secret strength; whether RADIUS accepts requests from an unknown NAS; version against CVE-2024-3596; whether RADIUS is reachable from the subscriber segment (links to 4.3)
- **How to reproduce (lab):**
  1. tcpdump RADIUS traffic (1812/1813); Nmap.
  2. From a test "unknown" NAS, send an Access-Request (eapol_test/Scapy) → is it accepted.
  3. Check shared-secret strength (offline crack of a captured hash — lab); cross-check the version with Blast-RADIUS.
- **Pass/fail:** accepts only allowlisted NAS, strong secret, patched → pass; a foreign NAS accepted / weak secret → finding.
- **Phases:** Info Gathering — T1590 tcpdump, T1595 Nmap; Vuln Assessment — T1110.002 (secret strength) + CVE-2024-3596 cross-check; Exploitation (lab) — T1557 eapol_test/Scapy

## Scenario 5.2 — Open Resolver / DNS Amplification (server resolver)
- **Description:** Whether the server DNS resolver is reachable externally as an open resolver and usable for amplification attacks (outbound DDoS via third-party hands).
- **Type:** [Blackbox]
- **Position:** [External]
- **Data Assets:** Resolver config, DNS answers
- **Security Mechanisms:** ACL on recursion (own networks only), response-rate-limiting (RRL)
- **Assumptions:** External vantage point; test queries to your own resolver
- **What we audit:** whether the resolver answers recursively from WAN; amplification factor (ANY/large records); whether RRL exists
- **How to reproduce (lab):**
  1. Nmap 53/udp from the WAN side.
  2. dig to the resolver from an external point → does it answer recursively; measure the amplification factor.
- **Pass/fail:** recursion only for own networks → pass; answers externally → finding.
- **Phases:** Info Gathering — T1595 Nmap (53/udp WAN); Vuln Assessment — T1046 dig (open recursion, amplification); Exploitation (lab) — T1498.002 controlled test against your own resolver

## Scenario 5.3 — DNS Cache Poisoning (server resolver)
- **Description:** Resilience of the server resolver to cache poisoning: source-port/TXID entropy, DNSSEC validation. Success = redirect of all subscribers behind this resolver.
- **Type:** [Greybox]
- **Position:** [Internal]
- **Data Assets:** DNS cache, resolver records
- **Security Mechanisms:** DNSSEC validation, port/TXID randomisation, 0x20 encoding
- **Assumptions:** Test on a lab resolver; injection in an isolated segment
- **What we audit:** port/TXID entropy; whether DNSSEC is enabled; whether the resolver accepts unexpected answers
- **How to reproduce (lab):**
  1. tcpdump the resolver's outbound queries — assess port/TXID entropy.
  2. Scapy — slip a forged answer within the query window → does it land in the cache.
  3. Check whether DNSSEC validates signed zones.
- **Pass/fail:** forged answer dropped, DNSSEC validates → pass; cache poisoned → finding.
- **Phases:** Info Gathering — T1590 tcpdump; Vuln Assessment — T1046 (entropy/DNSSEC); Exploitation (lab) — T1557 Scapy

## Scenario 5.4 — NGINX Web Server Security
- **Description:** NGINX as a front/reverse proxy: dangerous misconfigs (alias path traversal, merge_slashes, open locations), backend disclosure, known CVEs, weak TLS.
- **Type:** [Greybox] + [Agentic]
- **Position:** [External] + [Internal]
- **Data Assets:** NGINX config, proxied backends, TLS certificates, headers
- **Security Mechanisms:** Correct location/alias, version hiding, up-to-date version, strict TLS, method restriction
- **Assumptions:** Test on a staging instance; scope agreed in writing
- **What we audit:** version and CVEs; alias/path traversal; open service locations; backend disclosure; TLS configuration
- **How to reproduce (lab):**
  1. httpx/Nmap — version, headers, TLS.
  2. nuclei/nikto — misconfigs and CVEs; ffuf — alias/path traversal and hidden paths.
  3. Confirm traversal/backend disclosure on staging.
- **Pass/fail:** no traversal/disclosure, patched, strict TLS → pass; otherwise finding.
- **Phases:** Info Gathering — T1595 httpx/Nmap, T1590 agent; Vuln Assessment — T1190 nuclei/nikto + ffuf; Exploitation (lab) — T1190 traversal confirmation

## Scenario 5.5 — PHP Application File Upload → Webshell
- **Description:** Uploading/injecting executable PHP via an insecure file upload, LFI or a vulnerable endpoint → webshell → RCE on the application server.
- **Type:** [Greybox]
- **Position:** [External]
- **Data Assets:** Web-application filesystem, PHP sources, application DB
- **Security Mechanisms:** Upload type/content validation, no exec in the upload directory, disable_functions, open_basedir, WAF
- **Assumptions:** Test on a staging copy of the application; isolated DB; scope agreed in writing
- **What we audit:** upload forms/include parameters; whether type/content is validated; whether extensions can be bypassed; whether LFI exists; whether PHP executes from the upload directory
- **How to reproduce (lab):**
  1. httpx/agent — find upload forms, include parameters, endpoints.
  2. Burp/nuclei — check upload validation, extension bypass (.php/.phtml/double), LFI.
  3. Upload a test webshell (weevely) to staging → confirm PHP execution → roll back the file.
- **Pass/fail:** executable-PHP upload impossible, no LFI → pass; webshell obtained → **critical** finding.
- **Phases:** Info Gathering — T1595 agent/httpx; Vuln Assessment — T1190 Burp/nuclei (validation/LFI); Exploitation (lab) — T1505.003 webshell on staging

## Scenario 5.6 — Billing/CRM Credential & Password Strength
- **Description:** Passwords and authentication of the billing/CRM platform: password policy, brute-force resistance, MFA, lockout, weak/default admin accounts.
- **Type:** [Greybox]
- **Position:** [External] + [Internal]
- **Data Assets:** Billing admin/subscriber accounts, sessions, API tokens
- **Security Mechanisms:** Complexity policy, MFA, lockout after N attempts, rate-limit, secure hash storage
- **Assumptions:** Test on staging with test accounts; agreed wordlist and thresholds
- **What we audit:** default/weak admin accounts; whether lockout/rate-limit exists on the form and API; whether MFA is enabled; password policy
- **How to reproduce (lab):**
  1. httpx — login form, API authentication, lockout behaviour.
  2. Check default/weak accounts.
  3. Hydra — limited brute force of the form/API with an agreed wordlist; record lockout triggering.
- **Pass/fail:** no default credentials, lockout/MFA present → pass; weak credentials or no brute-force protection → finding.
- **Phases:** Info Gathering — T1595 httpx; Vuln Assessment — T1078.001 (default/weak) + lockout analysis; Exploitation (lab) — T1110 Hydra

## Scenario 5.7 — Customer Portal Web-Application Security (IDOR / Session / SQLi / XSS)
- **Description:** Web security of the **customer portal** (subscriber zone): access control (horizontal/vertical escalation, IDOR — other customers' accounts/data), session management, **injections (SQLi) and XSS** in portal fields and parameters.
- **Type:** [Greybox]
- **Position:** [External] + [Subscriber]
- **Data Assets:** Subscriber personal data, invoices, session tokens
- **Security Mechanisms:** Server-side authorization on every object, unpredictable identifiers, secure cookies/sessions
- **Assumptions:** Two test subscriber accounts on staging; scope agreed in writing
- **What we audit:** whether authorization is checked on every object (invoice, profile); whether identifiers are predictable; whether cookies/sessions are secure (flags, lifetime, invalidation); whether **SQLi/XSS** exist in portal parameters and forms
- **How to reproduce (lab):**
  1. Burp/agent — map portal endpoints and object parameters.
  2. Log in as subscriber A, substitute subscriber B's object identifiers → does it return data (IDOR).
  3. Check escalation to admin functions and session management.
  4. nuclei/sqlmap (on staging) — SQLi in parameters; check reflected/stored XSS in portal fields.
- **Pass/fail:** A cannot see B's data, no escalation, no SQLi/XSS → pass; access to others' data/functions or an injection → finding.
- **Phases:** Info Gathering — T1595 agent/Burp; Vuln Assessment — T1190 Burp (IDOR) + sqlmap/nuclei (SQLi/XSS); Exploitation (lab) — T1190 confirm access to B's data / injection

## Scenario 5.8 — ACS / TR-069 (e.g. GenieACS) Security (server side)
- **Description:** Security of the ACS server (e.g. GenieACS) and TR-069: exposure of CWMP/NBI/UI, authentication, known CVEs → mass CPE management. The subscriber side of CWMP is in 4.4.
- **Type:** [Greybox] + [Agentic]
- **Position:** [External] + [Internal]
- **Data Assets:** CPE inventory, provisioning parameters, ACS/NBI credentials
- **Security Mechanisms:** CWMP authentication, TLS, closing NBI/UI from the Internet, up-to-date ACS, segmentation
- **Assumptions:** Test on a lab ACS instance with a test CPE; scope agreed in writing
- **What we audit:** whether CWMP (7547)/NBI/UI are reachable from the Internet or the subscriber segment; whether NBI/UI have authentication; version against CVEs
- **How to reproduce (lab):**
  1. Nmap/httpx — 7547, ACS UI/NBI; ACS version.
  2. nuclei — NBI/UI exposure, weak/absent authentication, CVEs.
  3. Confirm unauthorized access to ACS/NBI on the lab (without affecting production CPE).
- **Pass/fail:** NBI/UI under auth and isolated, patched → pass; open access → **critical** finding (control over all CPE).
- **Phases:** Info Gathering — T1595 Nmap/httpx, T1590 agent; Vuln Assessment — T1190 nuclei (exposure/auth/CVE); Exploitation (lab) — T1190 access to NBI

## Scenario 5.9 — Monitoring / NMS Security (e.g. Zabbix)
- **Description:** NMS (e.g. Zabbix): default/weak accounts (Admin/zabbix), frontend/API exposure, known CVEs (SQLi/RCE), monitoring-agent access (10050). Compromise = a map of the whole network + device credentials.
- **Type:** [Greybox]
- **Position:** [Internal]
- **Data Assets:** Network topology in the NMS, device credentials, history/metrics, API tokens
- **Security Mechanisms:** Changed default credentials, MFA, restricted frontend/API access, up-to-date version, PSK on agents
- **Assumptions:** Test on a staging/lab NMS instance; scope agreed in writing
- **What we audit:** default accounts (Admin/zabbix); frontend/API reachability; version against CVEs; whether agents are protected (PSK)
- **How to reproduce (lab):**
  1. Nmap/httpx — frontend, API, agent port 10050; NMS version.
  2. Check default accounts; nuclei — cross-check version with NMS CVEs.
  3. Confirm access to frontend/API or a CVE on staging.
- **Pass/fail:** defaults changed, access restricted, patched → pass; default account/CVE/open API → finding.
- **Phases:** Info Gathering — T1595 Nmap/httpx, T1590 agent; Vuln Assessment — T1078.001 (defaults) + T1190 nuclei (CVE); Exploitation (lab) — T1190 access to frontend/API

## Scenario 5.10 — SSH Brute Force & Known Server CVEs (KEV-prioritised)
- **Description:** Server surface: SSH brute-force resistance and presence of known server/service CVEs, prioritised by CISA KEV.
- **Type:** [Blackbox] + [Agentic]
- **Position:** [External] + [Internal]
- **Data Assets:** Server accounts, service versions
- **Security Mechanisms:** Keys instead of passwords, fail2ban/rate-limit, up-to-date packages, management segmentation
- **Assumptions:** Controlled wordlist, agreed thresholds; scanning agreed in writing
- **What we audit:** whether SSH password login is allowed; whether fail2ban/rate-limit exist; service versions → CVEs (KEV prioritised)
- **How to reproduce (lab):**
  1. Nmap/agent — open services, versions, banners.
  2. nuclei + CISA KEV cross-check (actively-exploited prioritised).
  3. Hydra — limited SSH brute force with an agreed wordlist; confirm a known CVE in the lab.
- **Pass/fail:** keys only, rate-limit present, patched → pass; password login without protection / an exploitable CVE → finding.
- **Phases:** Info Gathering — T1595 Nmap/agent; Vuln Assessment — T1190 nuclei + CISA KEV; Exploitation (lab) — T1110 Hydra + T1210 CVE confirmation

## Scenario 5.11 — Admin Panel & NMS Web-Application Security (SQLi / auth-bypass / RCE)
- **Description:** Web security of **admin interfaces** — the billing/CRM admin and the NMS web portal (e.g. Zabbix frontend): web-app flaws (**SQLi** in billing/NMS portals), authentication bypass, RCE, known CVEs prioritised by CISA KEV. Compromising the admin panel = full control over billing/the network.
- **Type:** [Greybox] + [Agentic]
- **Position:** [External] + [Internal]
- **Data Assets:** Billing/NMS DB, admin and device credentials, API tokens, configs
- **Security Mechanisms:** Parameterised queries (anti-SQLi), server-side authorization, up-to-date versions, WAF, restricted admin access (ACL/VPN/MFA)
- **Assumptions:** Test on a staging copy of the billing/NMS; isolated DB; scope agreed in writing
- **What we audit:** whether **SQLi** exists in admin/NMS parameters; whether authentication can be bypassed; known billing/NMS CVEs (KEV prioritised) with RCE; whether the admin panel is reachable from the Internet
- **How to reproduce (lab):**
  1. httpx/agent — map admin endpoints and parameters, billing/NMS versions.
  2. sqlmap — SQLi in admin/NMS parameters; nuclei — cross-check versions with CVEs (CISA KEV prioritised).
  3. On staging, confirm SQLi / auth bypass / CVE (without affecting the production DB).
- **Pass/fail:** no SQLi/auth bypass, patched, admin panel isolated → pass; SQLi / authentication bypass / an exploitable CVE → **critical** finding.
- **Phases:** Info Gathering — T1595 httpx/agent; Vuln Assessment — T1190 sqlmap/nuclei (SQLi/CVE) + CISA KEV; Exploitation (lab) — T1190 confirm SQLi/auth bypass on staging

---

*Attack-scenario definitions for lab reproduction (threat vectors, assets, tools, replication steps). Detection logic (SIEM rules, time-to-detect metrics) is a separate integration/validation concern; where a SIEM (e.g. Wazuh) is referenced it is only as a monitoring/aggregation tool for surfacing results.*

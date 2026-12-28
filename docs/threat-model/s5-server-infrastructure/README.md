# S5 — Server Infrastructure (AAA / Web / DNS / Monitoring)

**System Assets (section):** RADIUS/AAA (e.g. FreeRADIUS), server-side DNS resolver (e.g. PowerDNS/Knot + RPZ), reverse proxy / web front (e.g. NGINX), ISP billing/CRM platform, subscriber portal, ACS/TR-069 (e.g. GenieACS), NMS (e.g. Zabbix), Linux servers.

> DNS boundary (both router and server): **5.2/5.3 — the dedicated server resolver** (PowerDNS/Knot); DNS **on the MikroTik router** — in 2.5; **RPZ blocking of C2 via abuse.ch/Spamhaus feeds** (botnet detection) — in 4.7 (subscriber egress).

## Scenarios

- [5.1 — RADIUS Shared Secret & Spoofed Access-Request](5.1-radius-shared-secret-and-spoofed-access-request.md)
- [5.2 — Open Resolver / DNS Amplification (server resolver)](5.2-open-resolver-dns-amplification-server-resolver.md)
- [5.3 — DNS Cache Poisoning (server resolver)](5.3-dns-cache-poisoning-server-resolver.md)
- [5.4 — NGINX Web Server Security](5.4-nginx-web-server-security.md)
- [5.5 — PHP Application File Upload → Webshell](5.5-php-application-file-upload-webshell.md)
- [5.6 — Billing/CRM Credential & Password Strength](5.6-billing-crm-credential-and-password-strength.md)
- [5.7 — Customer Portal Web-Application Security (IDOR / Session / SQLi / XSS)](5.7-customer-portal-web-application-security-idor-session-sqli-xss.md)
- [5.8 — ACS / TR-069 (e.g. GenieACS) Security (server side)](5.8-acs-tr-069-e-g-genieacs-security-server-side.md)
- [5.9 — Monitoring / NMS Security (e.g. Zabbix)](5.9-monitoring-nms-security-e-g-zabbix.md)
- [5.10 — SSH Brute Force & Known Server CVEs (KEV-prioritised)](5.10-ssh-brute-force-and-known-server-cves-kev-prioritised.md)
- [5.11 — Admin Panel & NMS Web-Application Security (SQLi / auth-bypass / RCE)](5.11-admin-panel-and-nms-web-application-security-sqli-auth-bypass-rce.md)
- [5.12 — Network Documentation / IPAM (e.g. NetBox) Web-App Security](5.12-netbox-network-documentation-web-app-security.md)

> **Web applications** (5.4–5.9, 5.11, 5.12) share one methodology — the
> [Web-App Test Profile](../webapp-profile.md) (WA-0 version → WA-3 access control /
> "rogue admin" → WA-5 CVE). Each app's parameters live in a [target card](../webapps/).

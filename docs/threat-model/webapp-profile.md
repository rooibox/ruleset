# Web-Application Test Profile (WA-0 … WA-5)

A single, reusable methodology that **every management web application** on the ISP
estate is run through — billing/CRM, customer portal, ACS/TR-069, NMS, and the
network-documentation / IPAM app. The per-perimeter scenarios in
[S5](s5-server-infrastructure/) describe *what* the threat is for each app; this profile
is the shared *how*, so every web app gets the same rigour.

> **Two questions this profile always answers**, on top of "what is open":
> 1. **Which exact product and version is running?** (WA-0 → feeds the CVE check).
> 2. **What happens if an unauthorised "admin" gets in?** (WA-3 — broken access control:
>    unauthenticated admin access, authentication bypass, privilege escalation, IDOR.)

Each web app is registered as a **target** under [webapps/](webapps/) with its own
parameters (product, how to read the version, admin URL, default accounts, admin-only
functions). A new app = one target file; the methodology below does not change.

Targets are tested on a **staging / lab copy** with an isolated database and written,
agreed scope. Mapping to MITRE ATT&CK and to `scenario_id` is given per step.

---

## WA-0 — Fingerprint & version

Determine the **exact product and version** — this is the input to the CVE check (WA-5),
so it is never skipped.

- `httpx`, `whatweb`, favicon hash, response headers, login-page / footer markers,
  product-specific version endpoints (see each target card).
- Record: product, version, build, exposed framework/stack, TLS.
- ATT&CK: **T1595** (active scanning), **T1590** (gather victim network info / agentic recon).

## WA-1 — Exposure / attack surface

Which UI, API and admin endpoints are reachable, and **from where** (WAN / subscriber
segment / management VLAN). An admin panel reachable from the Internet or the subscriber
line is itself a finding.

- `nmap`, `httpx`, directory/endpoint discovery, API/GraphQL enumeration.
- ATT&CK: **T1595**, **T1190** (exposed application).

## WA-2 — Authentication strength

- Default / weak accounts (per-product list in the target card).
- Brute-force protection: lockout after N attempts, rate-limit on **both** form and API.
- MFA present and enforced for admin roles.
- Password policy; secure hashing / no credential leakage in responses.
- ATT&CK: **T1078.001** (default accounts), **T1110** (brute force, limited & agreed).

## WA-3 — Access control / "rogue admin" ⭐

The core check for *"what if an unauthorised admin gets in"* — OWASP A01 (Broken Access
Control) + A07 (Authentication Failures):

- **Unauthenticated access to admin functions** — forced browsing / direct URL to admin
  pages, APIs and exports without a session.
- **Authentication bypass** — parameter tampering, JWT/SSO misconfiguration, known
  auth-bypass CVEs for the product.
- **Privilege escalation** — a low-privilege or subscriber account reaching admin-only
  functions (role tampering, mass-assignment, hidden endpoints).
- **IDOR** — reading/altering other tenants' or users' objects by changing identifiers.
- **Session handling** — fixation, missing invalidation on logout, cookie flags
  (`HttpOnly`, `Secure`, `SameSite`), token lifetime.
- Tooling: Burp / manual, `nuclei` auth-bypass templates.
- ATT&CK: **T1190**, **T1078** (valid/abused accounts).

## WA-4 — Injection

- **SQLi** in app parameters (`sqlmap`), **XSS** (reflected/stored), and
  template/command injection where the stack allows.
- ATT&CK: **T1190**.

## WA-5 — Known CVEs (KEV-prioritised)

- Map the WA-0 version to known CVEs, **CISA KEV first** (actively exploited), then RCE
  and auth-bypass classes; confirm on staging only.
- Tooling: `nuclei`, CVE/KEV cross-reference.
- ATT&CK: **T1190**, **T1210** (exploitation of remote services).

---

## Pass / fail (per target)

Pass when: exact version is patched against KEV; admin surface is isolated (not reachable
from WAN/subscriber); no default/weak accounts, lockout + MFA on admin; **no
unauthenticated admin access, no auth bypass, no privilege escalation, no IDOR**; no
SQLi/XSS. **Any** of: an exposed admin panel, auth bypass, privilege escalation to admin,
IDOR across tenants, SQLi, or an exploitable KEV CVE → **critical** finding (an
unauthorised admin = full control of that application's data).

## Targets

See [webapps/](webapps/) — one card per application, each cross-referenced to its
`scenario_id` in [S5](s5-server-infrastructure/):

| Target | App | scenario_id |
|---|---|---|
| [genieacs-acs](webapps/genieacs-acs.md) | ACS / TR-069 (GenieACS) | 5.8 |
| [billing](webapps/billing.md) | Billing / CRM admin | 5.6, 5.11 |
| [customer-portal](webapps/customer-portal.md) | Subscriber self-service portal | 5.7 |
| [zabbix-nms](webapps/zabbix-nms.md) | NMS web portal (Zabbix) | 5.9, 5.11 |
| [netbox-docs](webapps/netbox-docs.md) | Network documentation / IPAM (NetBox) | 5.12 |

> Front proxy (NGINX, 5.4) and PHP upload → webshell (5.5) are web-server-level scenarios
> that apply underneath these apps; run WA-0/WA-1/WA-5 against the proxy as part of each
> target's surface.

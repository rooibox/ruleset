# Target — Billing / CRM Admin

Runs the shared [Web-App Test Profile](../webapp-profile.md). → scenario_id **5.6**
(credentials/auth) and **5.11** (admin web-app flaws: SQLi / auth-bypass / RCE).

- **Product:** ISP billing / CRM / provisioning platform (admin interface). Representative
  of the billing class.
- **Version (WA-0):** login-page / footer / changelog markers; API version endpoint where
  exposed.
- **Surface (WA-1):** admin UI (e.g. `/admin`), REST API, subscriber-facing endpoints.
  Admin must be restricted (ACL/VPN/MFA), not reachable from the Internet.
- **Default/weak accounts (WA-2):** vendor default admin; check password policy, lockout
  on form **and** API, MFA on admin roles.
- **Admin-only functions (WA-3 — "rogue admin"):** user/role management, API-key issue,
  finance/invoicing, provisioning actions, config/import. Probe: unauthenticated reach of
  admin endpoints, auth bypass, low-priv/staff → full-admin escalation, IDOR across
  customers.
- **Injection (WA-4):** SQLi/XSS in admin and search parameters (`sqlmap`).
- **CVEs (WA-5):** map the platform version → CVEs, CISA KEV first (SQLi/RCE classes).
- **Why critical:** the billing admin holds **subscriber PII + money flows** — an
  unauthorised admin = full control of billing.

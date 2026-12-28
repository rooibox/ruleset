# Target — Network Documentation / IPAM (NetBox)

Runs the shared [Web-App Test Profile](../webapp-profile.md). → scenario_id **5.12**.

- **Product:** NetBox (network documentation / IPAM / DCIM). Representative of the app
  class (phpIPAM, NetBox, LibreNMS inventory, etc.).
- **Version (WA-0):** `GET /api/status/` → JSON field `netbox-version`; also UI footer.
- **Surface (WA-1):** UI `/`, REST API `/api/`, GraphQL `/graphql/`, login `/login/`,
  admin `/admin/` (Django). Should be reachable only from the management segment.
- **Default/weak accounts (WA-2):** public demo uses `admin/admin`; check for unchanged
  superuser, missing MFA, no lockout.
- **Admin-only functions (WA-3 — "rogue admin"):** user/token administration
  (`/users/tokens/`), custom **scripts & reports** (can execute server-side code),
  bulk import/export, the **secrets/credentials** store. Probe: unauthenticated reach of
  `/api/` objects and `/admin/`, API-token scope abuse, low-priv → admin escalation,
  IDOR on object IDs.
- **Injection (WA-4):** SQLi/XSS in search and custom-field parameters.
- **CVEs (WA-5):** map `netbox-version` → CVEs, CISA KEV first.
- **Why critical:** NetBox is the **blueprint of the whole network** plus any stored
  secrets — an unauthorised admin here maps and can pivot the entire estate.

# Target — Subscriber Self-Service Portal

Runs the shared [Web-App Test Profile](../webapp-profile.md). → scenario_id **5.7**.

- **Product:** subscriber self-service portal (customer zone of the billing platform).
- **Version (WA-0):** shares the billing platform build; read from login/footer markers.
- **Surface (WA-1):** portal UI and API, reachable from the Internet/subscriber side by
  design — so access control is the whole game.
- **Accounts (WA-2):** two **test subscriber accounts** (A and B) on staging; check
  session cookie flags, lifetime, invalidation on logout.
- **Access control (WA-3 — the main event here):** log in as A, swap B's object
  identifiers (invoices, profile, tickets) → **IDOR**; attempt vertical escalation from a
  subscriber role to **admin/staff functions**; test for predictable identifiers.
- **Injection (WA-4):** SQLi/XSS in portal fields and parameters (`sqlmap`, reflected/
  stored XSS).
- **CVEs (WA-5):** map the platform version → CVEs, CISA KEV first.
- **Why critical:** a subscriber reaching another subscriber's data (or admin functions)
  = mass PII exposure from the Internet.

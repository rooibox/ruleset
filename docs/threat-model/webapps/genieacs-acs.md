# Target — ACS / TR-069 (GenieACS)

Runs the shared [Web-App Test Profile](../webapp-profile.md). → scenario_id **5.8**
(server side; subscriber/CWMP side is 4.4).

- **Product:** GenieACS (ACS / TR-069 / CWMP). Representative of the ACS class.
- **Version (WA-0):** package/build of the GenieACS services; UI banner.
- **Surface (WA-1):** UI `:3000`, NBI (REST) `:7557`, CWMP `:7547`, FS `:7567`. CWMP must
  not be reachable from the Internet; UI/NBI must be isolated from WAN and the subscriber
  segment.
- **Default/weak accounts (WA-2):** historically **no authentication** on UI/NBI by
  default — treat open UI/NBI as the primary finding; check for added auth and MFA.
- **Admin-only functions (WA-3 — "rogue admin"):** device provisioning, **presets /
  provisions** (server-side scripts), firmware push, bulk CPE operations via NBI. Probe:
  unauthenticated reach of UI/NBI, API object access without a session, and whether NBI
  lets an unauthorised caller act on **all** CPE.
- **Injection (WA-4):** parameter injection on NBI queries where applicable.
- **CVEs (WA-5):** map the GenieACS version → CVEs, CISA KEV first.
- **Why critical:** control of the ACS = **control of every CPE** (mass config/firmware
  push).

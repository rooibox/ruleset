# Target — NMS Web Portal (Zabbix)

Runs the shared [Web-App Test Profile](../webapp-profile.md). → scenario_id **5.9** (NMS
service) and **5.11** (admin web-app flaws).

- **Product:** Zabbix NMS web frontend. Representative of the NMS class.
- **Version (WA-0):** `POST /api_jsonrpc.php` method `apiinfo.version` (**no auth
  required**); also the login-page footer.
- **Surface (WA-1):** frontend `/zabbix.php`, API `/api_jsonrpc.php`, agent port
  `10050/tcp`. Frontend/API should be restricted to the management segment.
- **Default/weak accounts (WA-2):** `Admin/zabbix`, `guest`; check MFA, lockout, agent
  PSK.
- **Admin-only functions (WA-3 — "rogue admin"):** `user.create`, **global/action
  `script.execute`** (runs commands → RCE), configuration export/import, media/token
  management. Probe: unauthenticated frontend/API reach, auth bypass, low-priv → Super
  Admin escalation, IDOR on host/item IDs.
- **Injection (WA-4):** SQLi in frontend parameters (historic Zabbix SQLi CVEs).
- **CVEs (WA-5):** map the version → CVEs, CISA KEV first (SQLi/RCE classes).
- **Why critical:** the NMS holds the **map of the whole network + device credentials** —
  an unauthorised admin sees everything and can run commands.
